# Feature: Levi panel – osnova + Predlogi tab
 
**Commit:** SCRUM-133 Levi panel – osnova + Predlogi tab
 
---
 
## `app/page.tsx` (prej `app/app/page.tsx`)
 
* **Namen:** Glavna stran aplikacije — sestavlja celoten layout z mapo in levim panelom. Prejšnja verzija je bila stub (`<p>Mapa in stvari</p>`), zdaj je to dejanski app shell.
* **Način:** `MapView` se naloži dinamično (`ssr: false`) zaradi Leaflet SSR omejitev. Layout uporablja absolutno pozicioniranje: mapa zapolni celoten zaslon (`inset-0 z-0`), levi panel pa leži nad njo (`z-10`). Vse skupaj je zavito v `<ToastProvider>`, ki omogoča globalni dostop do toast obvestil.
```tsx
<ToastProvider>
  <div className="relative h-screen w-full overflow-hidden select-none bg-gray-50">
    {/* Ozadje: interaktivna mapa */}
    <div className="absolute inset-0 z-0">
      <MapView />
    </div>
    {/* Levi panel nad mapo */}
    <div className="absolute left-0 top-0 h-full pointer-events-none z-10">
      <div className="pointer-events-auto h-full">
        <LeftPanel />
      </div>
    </div>
  </div>
</ToastProvider>
```
 
**Zakaj `pointer-events-none` + `pointer-events-auto`?**
Wrapper div levega panela pokriva celotno višino zaslona. Brez `pointer-events-none` bi ta div "ujel" vse klike na mapo desno od panela in jih blokiral. `pointer-events-none` to prepreči — klike spusti skozi na mapo. `pointer-events-auto` ga nato vrne nazaj samo na notranjem divu, kjer je dejanski panel, da gumbi in tabi ostanejo klikabilni.
 
`select-none` na root divu prepreči nenamerno označevanje besedila med interakcijo z mapo.
 
---
 
## `components/map/MapView.tsx` (sprememba)
 
* **Namen:** Ob kliku na mapo se poleg zapisa koordinat v `mapStore` zdaj mapa tudi vizualno centrira na kliknjeno točko.
* **Sprememba:** `ClickHandler` sedaj uvozi `useMap` in ob vsakem kliku pokliče `map.setView()` z istim zoom levelom. S tem se mapa ne zoom-ira, ampak samo prestavi pogled na kliknjeno lokacijo.
```tsx
// prej
function ClickHandler() {
  const setClickedLocation = useMapStore((s) => s.setClickedLocation);
  const setActiveTab = useUiStore((s) => s.setActiveTab);
  useMapEvents({
    click(e) {
      setClickedLocation([e.latlng.lng, e.latlng.lat]);
      setActiveTab("lokacija");
    },
  });
  return null;
}
 
// zdaj
function ClickHandler() {
  const setClickedLocation = useMapStore((s) => s.setClickedLocation);
  const setActiveTab = useUiStore((s) => s.setActiveTab);
  const map = useMap(); // novo
  useMapEvents({
    click(e) {
      setClickedLocation([e.latlng.lng, e.latlng.lat]);
      setActiveTab("lokacija");
      map.setView([e.latlng.lat, e.latlng.lng], map.getZoom()); // novo
    },
  });
  return null;
}
```
 
> Koordinatni flip ostaja enak: Leaflet `{ lat, lng }` → GeoJSON `[lng, lat]` za store, `[lat, lng]` za `setView`.
 
---
 
## `components/panels/LeftPanel.tsx`
 
* **Namen:** Levi stranski panel z navigacijskimi tabi — glavna vstopna točka za predloge destinacij, informacije o kliknjenem mestu na mapi in prihodnje dogodke.
* **Način:** Ena datoteka z več notranjimi pod-komponentami (file-level komponente, ne exported). State panela (odprt/zaprt, aktivni tab, editing mode) živi v `uiStore`, koordinate kliknjenega mesta pa v `mapStore`. Komponenta ne upravlja lokalnega state-a za routing — vse teče skozi Zustand store.
### Struktura komponent
 
| Komponenta | Namen | Props |
|---|---|---|
| `LeftPanel` | Glavna komponenta — layout, toggle gumb, tab navigacija | / |
| `PredlogiTab` | Statične destinacije + top javni tripi iz API | `onDestinationClick` |
| `LokacijaTab` | Prikaz koordinat kliknjenega mesta | `coords: LonLat \| null` |
| `EventiTab` | Placeholder za prihodnje dogodke | `coords: LonLat \| null` |
| `StopFormBanner` | Baner za dodajanje stopa med urejanjem potovanja | `coords`, `tripId`, `onAdded` |
| `TripCard` | Kartica za prikaz enega tripa | `trip: Trip` |
| `EmptyState` | Prazen state z emoji in sporočilom | `message`, `emoji?` |
| `LoadingState` | Skeleton loader (3 animate-pulse kartice) | / |
 
---
 
### Tab navigacija
 
Panel ima tri tabe, definirane kot `LeftTab = "predlogi" | "lokacija" | "eventi"`:
 
| Tab ID | Label | Vsebina |
|---|---|---|
| `predlogi` | Predlogi | Destinacije + priljubljeni izleti |
| `lokacija` | Lokacija | Koordinate kliknjenega mesta na mapi |
| `dogodki` | Dogodki | Placeholder (implementacija v FE-11) |
 
Aktivni tab se bere in zapisuje v `uiStore.activeTab`. Klik na mapo (v `MapView.ClickHandler`) avtomatsko preklopi na `'lokacija'`. Klik na destinacijo v `PredlogiTab` prav tako preklopi na `'lokacija'`.
 
Tabi so renderirani pogojno:
 
```tsx
{activeTab === "predlogi" && <PredlogiTab onDestinationClick={handleDestinationClick} />}
{activeTab === "lokacija" && <LokacijaTab coords={clickedLocation} />}
{activeTab === "eventi" && <EventiTab coords={clickedLocation} />}
```
 
---
 
### `PredlogiTab`
 
Sestavljen iz dveh sekcij:
 
**1. Statične destinacije**
 
6 hardcodiranih lokacij (`DESTINATIONS[]`), prikazane v 2-stolpčni mreži gumbov. Vsaka destinacija ima ime, regijo, emoji, koordinate (`LonLat`) in zoom level.
 
```ts
interface Destination {
  name: string;
  region: string;
  emoji: string;
  coords: LonLat; // [lon, lat]
  zoom: number;
}
 
const DESTINATIONS: Destination[] = [
  { name: "Bled",      region: "Gorenjska",  emoji: "🏔️", coords: [14.1146, 46.3683], zoom: 13 },
  { name: "Ljubljana", region: "Osrednja",   emoji: "🏛️", coords: [14.5058, 46.0569], zoom: 13 },
  { name: "Piran",     region: "Primorska",  emoji: "⛵",  coords: [13.5697, 45.5281], zoom: 14 },
  { name: "Postojna",  region: "Notranjska", emoji: "🦇", coords: [14.2147, 45.7831], zoom: 13 },
  { name: "Bohinj",    region: "Gorenjska",  emoji: "🌊", coords: [13.9408, 46.2897], zoom: 13 },
  { name: "Maribor",   region: "Štajerska",  emoji: "🍇", coords: [15.6461, 46.5547], zoom: 13 },
]
```
 
Ob kliku na destinacijo se pokliče `handleDestinationClick` (definiran v `LeftPanel` z `useCallback`):
 
```ts
const handleDestinationClick = useCallback((dest: Destination) => {
  const map = (window as any).__leafletMap;
  if (map) {
    map.setView([toLat(dest.coords), dest.coords[0]], dest.zoom);
  }
  setClickedLocation(dest.coords);
  setActiveTab("lokacija");
}, [setClickedLocation, setActiveTab]);
```
 
> Dostop do Leaflet instance prek `window.__leafletMap` je workaround — Leaflet mapa živi izven React tree levega panela, zato `useMap()` tukaj ni na voljo.
 
**2. Priljubljeni izleti**
 
Ob mountu komponente se sproži fetch na `/api/trips?limit=5`. Rezultati se prikažejo kot seznam `TripCard` komponent. Podprti so trije stanja:
 
- **Loading** → `<LoadingState />` (skeleton)
- **Error** → `<EmptyState emoji="⚠️" />` z opisom napake
- **Empty** → `<EmptyState emoji="🤷" message="Ni javnih izletov." />`
- **Data** → seznam `<TripCard>` komponent
`cancelled` flag v `useEffect` prepreči race condition pri hitrem unmount:
 
```ts
useEffect(() => {
  let cancelled = false;
  async function fetchTopTrips() {
    try {
      const res = await apiClient.get<PaginatedTrips>("/api/trips?limit=5");
      if (!cancelled) setTopTrips(res.data.data ?? []);
    } catch {
      if (!cancelled) setError("Napaka pri nalaganju priljubljenih izletov.");
    } finally {
      if (!cancelled) setLoading(false);
    }
  }
  fetchTopTrips();
  return () => { cancelled = true; };
}, []);
```
 
---
 
### `TripCard`
 
Prikaže osnovne podatke enega tripa: naslov, opis (do 2 vrstici, `line-clamp-2`), število stopov, trajanje v dnevih in število ogledov.
 
```tsx
<div className="border border-gray-200 rounded-xl p-3 hover:border-blue-300 hover:bg-blue-50 ...">
  <h3>{trip.title}</h3>
  <p>{trip.description}</p>
  <span>📍 {trip.stops.length} stopi</span>
  <span>{trip.durationDays} dni</span>
  <span>👁 {trip.viewCount}</span>
</div>
```
 
Vsa polja razen `title` so opcijska — komponenta jih prikaže samo če obstajajo.
 
---
 
### `LokacijaTab`
 
Prikaže koordinate zadnje kliknjenega mesta na mapi. Če `coords` je `null` (ni bilo klika), prikaže `EmptyState` z navodilom.
 
```tsx
function LokacijaTab({ coords }: { coords: LonLat | null }) {
  if (!coords) return <EmptyState message="Klikni na mapo za informacije o lokaciji." emoji="📍" />;
 
  const lat = toLat(coords).toFixed(5);
  const lon = coords[0].toFixed(5);
 
  return (
    <div className="bg-blue-50 border border-blue-100 rounded-xl p-3">
      <p className="text-xs text-blue-500 font-medium mb-1">Koordinate</p>
      <p className="text-sm font-mono text-blue-800">{lat}, {lon}</p>
    </div>
  );
}
```
 
> Tab je zavestno minimalen — Wikipedia podatki in bližnji kraji bodo dodani v **FE-11**.
 
---
 
### `StopFormBanner`
 
Prikaže se samo kadar sta oba pogoja izpolnjena: `isEditingTrip === true` AND `clickedLocation !== null`. Torej je viden samo med aktivnim urejanjem potovanja, ko je uporabnik kliknil na mapo.
 
Ob kliku na gumb "Dodaj kot stop" pošlje POST na backend:
 
```ts
await apiClient.post(`/api/trips/${tripId}/stops`, {
  location: { type: "Point", coordinates: coords },
});
```
 
| Rezultat | Akcija |
|---|---|
| Uspeh | `show({ type: "success", message: "Stop uspešno dodan." })` + `setClickedLocation(null)` |
| Napaka | `show({ type: "error", message: "Napaka pri dodajanju stopa." })` |
| `tripId === null` | Gumb ni prikazan, namesto tega napis "Najprej shrani potovanje." |
 
`onAdded` callback (iz `LeftPanel`) počisti `clickedLocation`, s čimer se banner skrije po uspešnem dodajanju.
 
---
 
### Toggle gumb
 
Absolutno pozicioniran gumb (`‹` / `›`) se horizontalno premakne skupaj s panelom — pri odprtem panelu je prilepljen na desni rob panela (320px), pri zaprtem pa na rob zaslona (0px):
 
```tsx
<button
  style={{ left: leftPanelOpen ? "320px" : "0" }}
  className="absolute top-1/2 -translate-y-1/2 z-[1000] bg-white border border-gray-200 rounded-r-xl shadow-md p-2 ..."
>
  {leftPanelOpen ? "‹" : "›"}
</button>
```
 
`z-[1000]` zagotavlja, da je gumb vedno nad Leaflet mapo (ki ima privzeto `z-index` kontrolov na `~400`).
 
---
 
### State management pregled
 
| State | Store | Kdo piše | Kdo bere |
|---|---|---|---|
| `leftPanelOpen` | `uiStore` | `LeftPanel` (toggle) | `LeftPanel` |
| `activeTab` | `uiStore` | `LeftPanel`, `MapView.ClickHandler`, `handleDestinationClick` | `LeftPanel` |
| `isEditingTrip` | `uiStore` | zunanji (trip editor) | `LeftPanel` (pogoj za banner) |
| `activeTripId` | `uiStore` | zunanji (trip editor) | `StopFormBanner` |
| `clickedLocation` | `mapStore` | `MapView.ClickHandler`, `handleDestinationClick` | `LokacijaTab`, `EventiTab`, `StopFormBanner` |
 
---
 
### Koordinatni sistem
 
Enako kot drugod v projektu: vse koordinate v storih so `[lon, lat]` (GeoJSON format). `LokacijaTab` in `StopFormBanner` za prikaz in izračun latitude-a kličeta `toLat(coords)`, ki vrne `coords[1]`.

# Feature: Levi panel – Lokacija tab
 
**Commit:** SCRUM-134 Levi panel – Lokacija tab
 
---
 
## Pregled sprememb
 
Ta commit implementira FE-11 — Lokacija tab, ki je bil v prejšnjem commitu samo placeholder. Dodan je tudi renaming komponent iz slovenščine v angleščino (`PredlogiTab` → `ProposalTab`, `LokacijaTab` → `LocationTab`, `EventiTab` → `EventTab`). `app/page.tsx` je bil povrnjen na stub (`Home`), saj je dejanski app shell verjetno premaknjen drugam.
 
---
 
## `app/page.tsx`
 
* **Sprememba:** Datoteka je povrnjena na minimalni stub — vsebina app shella (mapa + levi panel + `ToastProvider`) je bila odstranjena.
```tsx
export default function Home() {
  return <div>Home page/landing page</div>;
}
```
 
---
 
## `components/panels/LeftPanel.tsx`
 
### Preimenovanje komponent
 
Komponente so bile preimenovane iz slovenščine v angleščino za konsistentnost:
 
| Staro ime | Novo ime |
|---|---|
| `PredlogiTab` | `ProposalTab` |
| `LokacijaTab` | `LocationTab` |
| `EventiTab` | `EventTab` |
 
---
 
### `LocationTab` (prej `LokacijaTab`)
 
* **Namen:** Prikaže podrobne informacije o kliknjenem mestu na mapi — koordinate, Wikipedia opis in bližnje lokacije (restavracije, nastanitve).
* **Sprememba:** Prej je bila komponenta minimalni placeholder (samo koordinate + opomba za FE-11). Zdaj sprejme `wiki`, `nearby`, `loading` in `error` kot props iz `LeftPanel`.
**Props:**
 
```ts
{
  coords: LonLat | null;
  wiki: { title: string; extract: string } | null;
  nearby: any[];
  loading: boolean;
  error: string | null;
}
```
 
**Stanja prikaza:**
 
| Stanje | Prikaz |
|---|---|
| `coords === null` | `EmptyState` z navodilom "Klikni na mapo" |
| `loading === true` | `LoadingState` (skeleton) |
| `error !== null` | `EmptyState` z emoji ⚠️ in opisom napake |
| `wiki !== null` | Naslov + kratek opis kraja |
| `nearby.length > 0` | Seznam bližnjih lokacij grupiranih po kategoriji |
| `nearby.length === 0` | `EmptyState` "Ni bližnjih lokalov ali hotelov." 🏜️ |
 
**Kategorizacija bližnjih lokacij:**
 
Bližnje lokacije se filtrirajo in grupirajo po `CATEGORIES[]` znotraj komponente:
 
```ts
const CATEGORIES = [
  {
    key: "restaurants",
    label: "🍽️ Restavracije",
    match: (p) => p.amenity && ["restaurant", "fast_food", "food_court"].includes(p.amenity),
  },
  {
    key: "hotels",
    label: "🏨 Nastanitve",
    match: (p) => p.tourism && ["hotel", "motel", "hostel", "guest_house", "apartment"].includes(p.tourism),
  },
];
```
 
Vsaka lokacija prikaže ime, razdaljo v metrih, delovni čas in kuhinjo (če obstajajo):
 
```tsx
<p>{place.name ?? "Brez imena"}</p>
<p>{place.distance_m}m</p>        // opcijsko
<p>🕐 {place.opening_hours}</p>   // opcijsko
<p>🍴 {place.cuisine}</p>         // opcijsko
```
 
---
 
### `locationData` state in data fetching
 
Celoten data fetching za Lokacija tab živi v `LeftPanel` kot lokalni state `locationData`:
 
```ts
const [locationData, setLocationData] = useState<{
  wiki: { title: string; extract: string } | null;
  nearby: any[];
  loading: boolean;
  error: string | null;
  lastCoords: LonLat | null;
}>({ wiki: null, nearby: [], loading: false, error: null, lastCoords: null });
```
 
`lastCoords` se uporablja za deduplication — fetch se ne sproži, če se koordinate niso spremenile:
 
```ts
if (
  locationData.lastCoords &&
  locationData.lastCoords[0] === clickedLocation[0] &&
  locationData.lastCoords[1] === clickedLocation[1]
) return;
```
 
**Debounce:** Fetch se sproži z 300ms zakasnitvijo, da se izogne nepotrbneim klici med hitrim klikanjem po mapi:
 
```ts
const timer = setTimeout(async () => {
  // ... fetch
}, 300);
return () => {
  cancelled = true;
  clearTimeout(timer);
};
```
 
**Paralelni fetch z `Promise.allSettled`:**
 
Oba zahtevka (Wikipedia + bližnje lokacije) se sprožita hkrati. `Promise.allSettled` zagotavlja, da napaka enega ne blokira drugega — vsak rezultat se obravnava neodvisno:
 
```ts
const [wikiResult, nearbyResult] = await Promise.allSettled([
  // 1. Wikipedia / city opis
  (async () => {
    // Nominatim reverse geocoding → ime mesta
    const geo = await fetch(`https://nominatim.openstreetmap.org/reverse?lat=${lat}&lon=${lon}&format=json`);
    const geoData = await geo.json();
    const city = geoData.address?.city || geoData.address?.town
               || geoData.address?.village || geoData.address?.municipality
               || geoData.address?.county;
    if (!city) return null;
    // Backend API → opis mesta
    const res = await apiClient.get(`/api/city/${city.replace(/\s+/g, "_")}`);
    return { title: res.data.city, extract: res.data.description };
  })(),
 
  // 2. Bližnje lokacije
  (async () => {
    const res = await apiClient.get(
      `/api/nearby?lat=${lat}&lon=${lon}&categories=restaurants,hotels&radius=200`
    );
    return res.data.places ?? [];
  })(),
]);
```
 
**Wikipedia pipeline podrobno:**
 
Nominatim vrne strukturiran `address` objekt. Iskanje mesta poteka po prioriteti: `city` → `town` → `village` → `municipality` → `county`. Ime mesta se nato pošlje na `/api/city/:slug` (backend), ki vrne Wikipedia opis. Presledki v imenu se zamenjajo z `_` za URL slug.
 
**Error handling:**
 
| Situacija | Rezultat |
|---|---|
| `wikiResult.status === "rejected"` | `wiki` se nastavi na `null` (brez prikaza, brez napake) |
| `nearbyResult.status === "rejected"` | `error` se nastavi na `"Napaka pri nalaganju bližnjih lokacij."` |
| Oba uspeta | Normalni prikaz |
 
Wiki napaka je tiha (ne prikaže error statea) — če Wikipedia podatkov ni, se preprosto ne prikaže nič.
 
**`cancelled` flag** prepreči race condition: če se `clickedLocation` spremeni preden se fetch zaključi, se rezultat zavrže:
 
```ts
let cancelled = false;
// ...
if (!cancelled) {
  setLocationData({ ... });
}
```
 
---
 
### State management — razširitev
 
`locationData` je lokalni state `LeftPanel` (ne Zustand) — podatki so vezani na življenjski cikel komponente in se ne rabijo deliti med drugimi komponentami.
 
Posodobljeni pregled state-a:
 
| State | Tip | Kdo piše | Kdo bere |
|---|---|---|---|
| `leftPanelOpen` | `uiStore` | `LeftPanel` (toggle) | `LeftPanel` |
| `activeTab` | `uiStore` | `LeftPanel`, `MapView.ClickHandler`, `handleDestinationClick` | `LeftPanel` |
| `isEditingTrip` | `uiStore` | zunanji (trip editor) | `LeftPanel` |
| `activeTripId` | `uiStore` | zunanji (trip editor) | `StopFormBanner` |
| `clickedLocation` | `mapStore` | `MapView.ClickHandler`, `handleDestinationClick` | `LocationTab`, `EventTab`, `StopFormBanner` |
| `locationData` | lokalni `useState` | `LeftPanel` (useEffect ob spremembi `clickedLocation`) | `LocationTab` |

# Feature: Levi panel – Eventi tab + Stop Creation Mode
 
**Commit:** Levi panel – Eventi tab + Stop Creation Mode (2 merga)
 
---
 
## Pregled sprememb
 
Ta commit prinaša več vzporednih izboljšav:
 
1. **`/api/places/resolve`** — nov API klic ki identificira POI pod kliknjeno točko
2. **Resolved POI kartica** — prikaz Google Places podatkov (ime, naslov, ocena, slika)
3. **Nominatim naslov** — prikaz ulice in mesta kadar ni POI
4. **`CollapsibleDescription`** — Wikipedia opis zložen na 2 stavka z "Prikazuj več"
5. **Stop Creation Mode** — `StopFormBanner` nadomeščen z enostavnim gumbom `+ Dodaj kot stop`
6. **`triggerAddStop`** signal — uiStore signal namesto direktnega API klica iz panela
7. **Paralelni fetch razširjen** — dodan `resolveResult` v `Promise.allSettled`
8. **`EventTab`** — implementiran iz placeholderja, z dropdown za izbiro mesta
9. **`MapRegistrar`** — nova komponenta za registracijo Leaflet instance v `window.__leafletMap`
10. **`PlaceMarker`** — rumeni marker na mapi za izbrani POI
11. **`mapStore`** — dodana `selectedPoi` in `selectedPlace` polja
---
 
## `app/app/page.tsx`
 
* **Sprememba:** Datoteka je obnovljena z minimalnim app shellom — `MapView` + `LeftPanel` v `relative h-screen` wrапperju. `ToastProvider` je tokrat izpuščen iz layouta (verjetno premaknjen višje v tree).
```tsx
export default function App() {
  return (
    <div className="relative h-screen w-full overflow-hidden">
      <MapView />
      <LeftPanel />
    </div>
  );
}
```
 
---
 
## `components/map/MapView.tsx`
 
### `MapRegistrar` (novo)
 
Nova notranja komponenta ki registrira Leaflet map instanco v `window.__leafletMap` ob mountu. To omogoča komponentam izven React-Leaflet tree (npr. `LeftPanel`) da kličejo metode mape brez prop drilling.
 
```tsx
function MapRegistrar() {
  const map = useMap();
  useEffect(() => {
    (window as any).__leafletMap = map;
  }, [map]);
  return null;
}
```
 
> Workaround je potreben ker `useMap()` deluje samo znotraj `<MapContainer>` — `LeftPanel` je izven tega konteksta.
 
### `ClickHandler` (sprememba)
 
Ob kliku na mapo se zdaj zoom minimalno nastavi na 15 (prej je ostal na trenutnem zoomu):
 
```tsx
// prej
map.setView([e.latlng.lat, e.latlng.lng], map.getZoom());
 
// zdaj
map.setView([e.latlng.lat, e.latlng.lng], Math.max(map.getZoom(), 15));
```
 
Dodan je tudi `setSelectedPlace(null)` ob kliku — prejšnji izbrani POI se počisti.
 
### `PlaceMarker` (novo)
 
Nova notranja komponenta ki riše rumen marker na mapi za trenutno izbrani POI (`mapStore.selectedPlace`). Ob spremembi `selectedPlace` pobriše stari marker in nariše novega.
 
```tsx
function PlaceMarker() {
  const map = useMap();
  const selectedPlace = useMapStore((s) => s.selectedPlace);
  const markerRef = useRef<L.Marker | null>(null);
 
  useEffect(() => {
    markerRef.current?.remove();
    if (!selectedPlace) return;
    // rumen DivIcon marker
    markerRef.current = L.marker([selectedPlace.lat, selectedPlace.lon], { icon })
      .bindPopup(`<strong>${selectedPlace.name ?? "Kraj"}</strong>`)
      .addTo(map)
      .openPopup();
    return () => { markerRef.current?.remove(); };
  }, [selectedPlace]);
 
  return null;
}
```
 
Marker je vizualno ločen od stop markerjev — rumena barva (`#EAB308`) z drop-shadow.
 
---
 
## `components/panels/LeftPanel.tsx`
 
### `CollapsibleDescription` (novo)
 
Nova pomožna komponenta za prikaz daljših besedil (Wikipedia opisi) z možnostjo razširitve. Besedilo se razdeli na stavke z regex `/[^.!?]+[.!?]+/g`, privzeto sta prikazana prva dva.
 
```tsx
function CollapsibleDescription({ text }: { text: string }) {
  const [expanded, setExpanded] = useState(false);
  const sentences = text.match(/[^.!?]+[.!?]+/g) ?? [text];
  const preview = sentences.slice(0, 2).join(" ");
  const hasMore = sentences.length > 2;
 
  return (
    <div className="text-xs text-gray-600 leading-relaxed">
      <p>{expanded ? text : preview}</p>
      {hasMore && (
        <button onClick={() => setExpanded((v) => !v)}>
          {expanded ? "Prikazuj manj" : "Prikazuj več..."}
        </button>
      )}
    </div>
  );
}
```
 
---
 
### `LocationTab` (razširitev)
 
Dobi tri nove propse: `resolved`, `street`, `addressCity`.
 
**Razširjene kategorije bližnjih lokacij:**
 
Prej sta bili samo 2 kategoriji, zdaj jih je 8:
 
| Kategorija | Label | OSM filter |
|---|---|---|
| `restaurants` | 🍽️ Restavracije | `amenity`: restaurant, fast_food, food_court, cafe, bar |
| `hotels` | 🏨 Nastanitve | `tourism`: hotel, motel, hostel, guest_house, apartment |
| `museums` | 🏛️ Muzeji | `tourism`: museum |
| `monuments` | 🗿 Spomeniki & Znamenitosti | `tourism`: monument, memorial, attraction, artwork, viewpoint |
| `nature` | 🌿 Narava & Parki | `leisure`: park, nature_reserve, garden |
| `churches` | ⛪ Cerkve & Kapele | `amenity`: place_of_worship ali `building`: church, chapel, cathedral |
| `castles` | 🏰 Gradovi & Trdnjave | `historic`: castle, fort, ruins, archaeological_site |
| `transport` | 🚌 Prevoz | `amenity`: bus_station, taxi, ferry_terminal |
 
**Resolved POI kartica:**
 
Kadar `/api/places/resolve` vrne `resolved: true`, se prikaže kartica z Google Places podatki:
 
```tsx
{!loading && resolved?.resolved && (
  <div className="border border-blue-100 bg-blue-50 rounded-xl p-3">
    <p>{resolved.google?.displayName?.text ?? resolved.osm?.name}</p>
    <p>{resolved.google?.formattedAddress}</p>
    <p>★ {resolved.google?.rating}</p>
    <img src={`https://places.googleapis.com/v1/${photo.name}/media?...`} />
  </div>
)}
```
 
Slika se naloži direktno iz Google Places API z `NEXT_PUBLIC_GOOGLE_PLACES_KEY`.
 
**Nominatim naslov (fallback):**
 
Kadar ni resolved POI, se prikaže ulica in mesto iz Nominatim reverse geocodinga:
 
```tsx
{!loading && !resolved?.resolved && (street || addressCity) && (
  <div className="border border-gray-100 bg-gray-50 rounded-xl p-3">
    <p>{street}</p>      {/* npr. "Prešernova 1" */}
    <p>{addressCity}</p> {/* npr. "Ljubljana" */}
  </div>
)}
```
 
**Klikabilne lokacije:**
 
Vsaka lokacija v seznamu je zdaj klikabilna — ob kliku se mapa z `flyTo` animira na lokacijo (zoom 18), izbrana lokacija se vizualno označi (modra obroba), in `onPlaceClick` nastavi `selectedPlace` v `mapStore`:
 
```tsx
onClick={() => {
  if (selectedId === place.id) {
    setSelectedId(null);
    onPlaceClick(null); // deselect
  } else {
    setSelectedId(place.id);
    map.flyTo([place.lat, place.lon], 18, { duration: 0.8, paddingTopLeft: [320, 0] });
    onPlaceClick(place);
  }
}}
```
 
`paddingTopLeft: [320, 0]` kompenzira levi panel (320px širok) da je marker viden na zaslonu.
 
**Wikipedia opis** je zdaj prikazan prek `<CollapsibleDescription>` namesto navadnega `<p>`.
 
---
 
### `EventTab` (implementacija)
 
Prej placeholder, zdaj polno implementiran tab z dropdown za izbiro mesta in fetchom dogodkov.
 
**Mesta:** hardcodiran seznam 6 mest (`EVENT_CITIES`):
 
```ts
const EVENT_CITIES = ["Ljubljana", "Maribor", "Koper", "Kranj", "Postojna", "Murska Sobota"];
```
 
**Data fetching:** ob vsaki spremembi izbranega mesta se sproži fetch na `/api/events/:city`:
 
```ts
useEffect(() => {
  let cancelled = false;
  async function fetchEvents() {
    const res = await apiClient.get<{ events: Event[] }>(`/api/events/${city}`);
    if (!cancelled) setEvents(res.data.events ?? []);
  }
  fetchEvents();
  return () => { cancelled = true; };
}, [city]);
```
 
**`Event` interface:**
 
```ts
interface Event {
  title: string;
  startDate?: string;
  endDate?: string;
  url?: string;
}
```
 
Vsak dogodek prikaže naslov, datum (formatiran z `toLocaleDateString("sl-SI")`) in opcijski link "Več info →".
 
---
 
### Stop Creation Mode (sprememba)
 
`StopFormBanner` komponenta je **odstranjena**. Nadomeščena je z enostavnim gumbom ki sproži `triggerAddStop()` signal iz `uiStore`:
 
```tsx
// prej
<StopFormBanner coords={clickedLocation} tripId={activeTripId} onAdded={() => setClickedLocation(null)} />
 
// zdaj
<div className="m-3 flex-shrink-0">
  <button onClick={() => triggerAddStop()} className="w-full py-2.5 bg-blue-600 ...">
    + Dodaj kot stop
  </button>
</div>
```
 
`triggerAddStop` je signal v `uiStore` — logika dodajanja stopa (API klic, toast, čiščenje statea) je premaknjena iz `LeftPanel` v komponento ki ureja potovanje (TripEditor). S tem `LeftPanel` ne pozna implementacijskih detajlov trip editinga.
 
---
 
### `locationData` state — razširitev
 
Dodata sta dve novi polji:
 
```ts
const [locationData, setLocationData] = useState<{
  wiki: { title: string; extract: string } | null;
  nearby: any[];
  loading: boolean;
  error: string | null;
  lastCoords: LonLat | null;
  resolved: any | null;   // novo – rezultat /api/places/resolve
  street: string | null;  // novo – ulica iz Nominatim
  addressCity: string | null; // novo – mesto iz Nominatim
}>({ ... });
```
 
### Paralelni fetch — razširitev
 
`Promise.allSettled` zdaj čaka na **3 klice** namesto 2. Wiki klic je razširjen da poleg Wikipedia podatkov vrne tudi `street` in `addressCity` iz Nominatim odgovora:
 
```ts
const [wikiResult, nearbyResult, resolveResult] = await Promise.allSettled([
  // 1. Nominatim reverse geocoding → ulica + mesto + wiki opis
  (async () => {
    const geoData = await fetch(`https://nominatim.openstreetmap.org/reverse?...&addressdetails=1`).then(r => r.json());
    const street = [geoData.address?.road, geoData.address?.house_number].filter(Boolean).join(" ") || null;
    const addressCity = geoData.address?.city ?? geoData.address?.town ?? geoData.address?.village ?? null;
    // ... wiki fetch
    return { wiki: wikiData, street, addressCity };
  })(),
 
  // 2. Bližnje lokacije (/api/nearby) — razširjen radius 500m, dodane kategorije
  (async () => {
    const res = await apiClient.get(`/api/nearby?...&categories=restaurants,hotels,museums,monuments,castles&radius=500`);
    return res.data.places ?? [];
  })(),
 
  // 3. NOVO: POI resolve (/api/places/resolve)
  (async () => {
    const res = await apiClient.get(`/api/places/resolve?lat=${lat}&lon=${lon}`);
    return res.data;
  })(),
]);
```
 
Če `resolveResult` vrne `resolved: true` in `osm?.name`, se avtomatsko nastavi `selectedPlace` v `mapStore` — marker se takoj prikaže na mapi.
 
---
 
## `store/mapStore.ts`
 
Dodani sta dve novi polji:
 
| Polje | Tip | Namen |
|---|---|---|
| `selectedPlace` | `{ lat, lon, name: string \| null } \| null` | Izbrani POI za prikaz `PlaceMarker` na mapi |
| `selectedPoi` | `{ lat, lon, name: string } \| null` | Rezervirano za prihodnje — ločeno od `selectedPlace` |
 
```ts
selectedPlace: null,
setSelectedPlace: (place) => set({ selectedPlace: place }),
selectedPoi: null,
setSelectedPoi: (poi) => set({ selectedPoi: poi }),
```
 
> `selectedPlace` in `selectedPoi` sta trenutno ločeni polji z rahlo različnima tipoma (`name: string | null` vs `name: string`).

Nazaj:
- [Dokumentacija lastnosti](Dokumentacija-lastnosti)