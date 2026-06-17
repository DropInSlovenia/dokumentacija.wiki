# Feature: Desni panel (potovanja) + vodenje izleta v živo

> Avtor: **Matija Dukarić** 
> Story: **SCRUM-136** — *liveStore · Desni panel · TripEditor · WebSocket · LiveNavigation*

Ta sklop pokriva celoten desni panel (brskanje in urejanje potovanj) ter vodenje izleta v realnem času (WebSocket, GPS, navigacija, izris poti na mapi). State izleta živi v lastnem `liveStore`, komunikacija z drugima članoma pa teče prek `uiStore` in `mapStore`.

## Pregled — Jira taski in datoteke

| Jira | Vsebina | Glavne datoteke |
|---|---|---|
| **SCRUM-140** | liveStore + temelji + B↔C polja | `store/liveStore.ts`, `store/uiStore.ts` (dodana polja) |
| **SCRUM-141** | RightPanel — browse javnih/zasebnih potovanj | `components/panels/RightPanel.tsx` |
| **SCRUM-137** | TripEditor — ustvari, uredi, upravljaj | `components/panels/trip/TripEditor.tsx` |
| **SCRUM-138** | WebSocket klient + useLiveSession | `lib/ws/wsClient.ts`, `hooks/useLiveSession.ts` |
| **SCRUM-139** | GPS streaming + LiveNavigation overlay | `components/live/LiveNavigation.tsx` |
| **SCRUM-136** | Izris poti na mapi (live flow) | `components/map/TripRouteLayer.tsx`, `LiveRouteLayer.tsx` (NOVA) |
| **SCRUM-170** | Backend: aktivni izlet, urejanje stopov, ogledi | `backend/controllers/tripsController.js` |

---

## SCRUM-140 · liveStore + temelji

**Namen:** Ločen Zustand store za stanje izleta v teku. Aktiven je samo med vodenjem (`isActive = true`); ko ni izleta, je v začetnem stanju.

**Ključna polja:** `isActive`, `activeTripId`, `currentStopIndex`, `currentStopId`, `gpsSignal`, `lastLat`/`lastLon`, `travelProfile`.

**Akcije:** `setActive(tripId, profile)`, `advanceStop(newIndex, stopId)`, `setLocation(lat, lon)`, `setGpsSignal(sig)`, `setCurrentStop(...)`, `clear()`.

Življenjski cikel: `setActive → advanceStop × N → clear`.

**B↔C komunikacija** (dodano v `uiStore`, lastnik B): `pendingStopFromMap`, `triggerAddStop()`, `clearPendingStop()` — B klikne »+ Dodaj stop« v levem panelu, C-jev TripEditor signal zazna in odpre stop formo.

---

## SCRUM-141 · RightPanel

**Namen:** Glavna komponenta desnega panela — brskanje potovanj v dveh zavihkih in vstopna točka za urejanje/zagon izleta.

**Način:** Panel ima tri stanja, ki se izključujejo:

| Stanje | Pogoj | Vsebina |
|---|---|---|
| Aktivni izlet | `liveStore.isActive` | read-only seznam stopov (`ActiveTripStops`) |
| Urejanje | `uiStore.isEditingTrip` | `<TripEditor />` |
| Privzeto | sicer | zavihka **Javna** / **Moja** s seznamom kartic |

**Zavihka:** interni tip `'javna' | 'zasebna'`, prikazana kot **Javna** in **Moja**.
- *Javna* → `GET /api/trips?limit=20`; vsaka kartica ima **»+ Shrani sebi«** (`POST /api/trips`, kopija v lastna potovanja). Po uspehu preklopi na *Moja* (remount → svež fetch).
- *Moja* → `GET /api/trips/my?limit=50`; gumb **»+ Novo potovanje«**, kartice z **Uredi** / **Briši** in gumbi za zagon.

**Zagon izleta (TripCard):** glede na napredek prikaže **🚀 Začni izlet** (svež) ali **▶ Nadaljuj izlet** + **Znova**; ko so vsi stopi obiskani, badge **✓ Zaključen** + **Začni znova** (s potrditvijo). `onStart(trip, fresh)` → `setActiveTrip` + `liveStore.setActive` + `wsClient.startTrip(id, 'driving', fresh)`.

---

## SCRUM-137 · TripEditor

**Namen:** Ustvarjanje in urejanje potovanja ter njegovih postaj.

**Polja potovanja:** naslov*, opis, začetni/končni datum (samodejni izračun trajanja v dnevih), stikalo **🌍 Javno / 🔒 Zasebno**, tagi. Shrani: **»Ustvari potovanje«** (nov) oz. **»Shrani«** (obstoječ).

**Stop forma:** odpre se na B-jev signal `pendingStopFromMap` (klik »+ Dodaj stop« v levem panelu). Polja: ime mesta*, prihod/odhod (HH:mm), dan, opis, kategorija. Koordinate prevzame iz `mapStore.clickedLocation` — prikaz `📍 46.123°N, 14.123°E` ali amber opozorilo, če uporabnik še ni kliknil na mapo. Shranjevanje: `PUT /api/trips/:id` s celotnim potovanjem in novim stopom → `onSaved` osveži `mapStore.activeTrip`.

Med aktivnim izletom so stopi v seznamu obarvani enako kot markerji na mapi (rdeč = naslednji, moder = obiskan, siv = neobiskan).

---

## SCRUM-138 · WebSocket klient + useLiveSession

**`lib/ws/wsClient.ts`** — singleton (ena WS povezava za celo aplikacijo).
- Povezava: `ws://host/live?token=<accessToken>` (browser WS ne podpira `Authorization` headerja → token v URL).
- Robustnost: heartbeat `ping` vsake 30 s, samodejni reconnect z **exponential backoffom** (razen kod `4000`/`4001` = neveljaven token / ni dostopa).
- Pošiljanje: `startTrip(id, profile, fresh)`, `stopTrip()`, `markVisited(stopId)`, `sendLocation(lat, lon)`, `sendTripUpdate(id, lon, lat)`.
- `on(type, handler)` vrne cleanup funkcijo (za `useEffect`).

> `fresh: true` = svež začetek (resetira `visitedAt`); `fresh: false` = nadaljuj od prvega neobiskanega stopa.

**`hooks/useLiveSession.ts`** — poveže WS evente s store-i. Effect se naroči enkrat; v handlerjih bere `getState()` (sveže vrednosti, brez stale closurov).

| WS event | Akcija |
|---|---|
| `start_trip` | popravi indeks, označi `isNext`, pošlje **prvo** lokacijo (šele ko backend potrdi → ni `NO_ACTIVE_TRIP`) |
| `stop_visited` | `advanceStop` + označi `isVisited`/`isNext` na `activeTrip` + toast |
| `stop_trip` | toast z `obiskani/skupaj`; ob `isLastStop` samodejen zaključek izleta |
| `error` | prevod kode (`NO_ACTIVE_TRIP`, `TRIP_NOT_FOUND` …) v slovensko sporočilo |

---

## SCRUM-139 · LiveNavigation + GPS

**Namen:** Overlay med vodenjem, ki povezuje A-jev GPS (`useGeolocation`) z WS navigacijo.

**Način:** ob `isActive` se zažene `startWatching` — vsak GPS premik (>50 m) kliče `liveStore.setLocation`, `wsClient.sendLocation` in `sendTripUpdate(id, lon, lat)`. Backend prek OSRM vrne `location_update` (`route.geometry/distance/duration/legs`, `nextStop`).

**Prikaz:** indikator GPS signala, ime naslednjega stopa, razdalja + ETA, prvo navodilo za pot. Gumba **✓ Obiskano** (`markVisited`) in **✕ Končaj** (`stopTrip` + `disconnect` + `clear` + `clearActiveTrip`).

Pomembni popravki: pravilna oblika `NavData` (`route`, kjer sta `distance`/`duration` objekta); ignoriranje `location_update` z `error` (ohrani zadnji znani stop); GPS indikator loči »nizko natančnost« (namizje, IP-geolokacija) od »ni signala«.

---

## SCRUM-136 · Izris poti na mapi (live flow)

Dve novi plasti, vstavljeni v `MapView` (A-jev fajl):

**`TripRouteLayer.tsx`** — OSRM cestne poti med stopi. `GET /api/trips/:id/route/geojson` ob spremembi `activeTrip._id` (geometrija se ne refetcha ob vsakem WS update-u). Barva segmenta se sproti izračuna iz `currentStopIndex`:

| Pogoj | Barva |
|---|---|
| izlet ni aktiven / pravkar začet | indigo `#6366F1` |
| obiskan segment | modra `#3B82F6` |
| prihodnji segment | siva, prekinjena |

**`LiveRouteLayer.tsx`** — real-time pot od GPS pozicije do naslednjega stopa; posluša `location_update` in ob vsakem riše `route.geometry` kot temno zeleno prekinjeno linijo (`#16A34A`).

---

## SCRUM-170 · Backend (aktivni izlet)

`controllers/tripsController.js`: podpora za aktivno sejo izleta (`activeSession`), urejanje stopov in štetje ogledov (`GET /:id` poveča `viewCount`, `sort=popular`). Skupaj z WS handlerji (Luka) in pretvorbo v GeoJSON to napaja vodenje v živo.

---

## Celoten tok (od zagona do konca)

```
Začni izlet (RightPanel)
  → setActiveTrip            (TripRouteLayer nariše poti)
  → liveStore.setActive      (LiveNavigation overlay)
  → wsClient.startTrip(id, profile, fresh)   → backend
backend: start_trip  → useLiveSession popravi indeks + pošlje prvo lokacijo
backend: location_update (OSRM)  → LiveNavigation (razdalja/ETA/navodilo) + LiveRouteLayer (zelena linija)
✓ Obiskano  → markVisited → stop_visited → advanceStop → markerji + barve segmentov
✕ Končaj    → stopTrip + disconnect + clear + clearActiveTrip
```

## Koordinatni sistem

Vse koordinate v store-ih so **`[lon, lat]`** (GeoJSON). Za WS `location_update` pošlji `[lon, lat]` (longitude prvi); za Leaflet (`setView`, `polyline`) obrni v `[lat, lon]`.

Nazaj:
- [Dokumentacija lastnosti](Dokumentacija-lastnosti)