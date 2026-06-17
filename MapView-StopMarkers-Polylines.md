# Feature: MapView + StopMarkers + Polylines

**Commit:** SCRUM-132 mapStore + uiStore + StopMarkers + polylines

---

## `components/map/MapView.tsx`

* **Namen:** Glavna Leaflet mapa (panel A) — inicializira tile layer, posluša klike in mountira markerje.
* **Način:** Wrappa `<MapContainer>` iz `react-leaflet`, znotraj pa dve notranji komponenti: `ClickHandler` in `StopMarkers`. Ob kliku na mapo pretvori Leaflet koordinate v GeoJSON format (`[lng, lat]`) in zapiše v `mapStore`, hkrati preklopi levi panel na tab `'lokacija'` prek `uiStore`.

```tsx
setClickedLocation([e.latlng.lng, e.latlng.lat]);
setActiveTab("lokacija");
```

Leaflet ikonski fix se izvede enkrat ob mountu prek `useLeafletIconFix()`.

Privzeto središče: **Slovenija** `[46.119944, 14.815333]`, zoom `8`.

---

## `components/map/StopMarkers.tsx`

* **Namen:** Riše Leaflet markerje in polyline sloje za stope aktivnega potovanja. Bere `activeTrip` iz `mapStore`, ne upravlja lastnega statea.
* **Način:** Imperativni Leaflet API znotraj `useEffect` — ob vsaki spremembi `activeTrip` pobriše stare layerje in nariše nove. React ne renderira nič (`return null`).

### Barve markerjev

| Barva | Pogoj |
|-------|-------|
| 🔵 modra | `stop.isVisited === true` |
| 🔴 rdeča | `stop.isNext === true` |
| ⚫ siva | vse ostalo |

Marker ikone so `L.DivIcon` z inline SVG, popup prikaže `stop.city` in opcijski `stop.description`.

### Polyline sloji

Stopi se razdelijo v dve skupini prek `splitStops()`:

```ts
visitedCoords   // obiskani + isNext → modra polna linija (#3B82F6, weight 4)
remainingCoords // preostali         → siva prekinjena linija (#9CA3AF, dashArray "8, 10")
```

**Koordinatni flip:** `Stop.location.coordinates` je `[lon, lat]` (GeoJSON) → Leaflet pričakuje `[lat, lon]`, zato se uporablja `toLat(coordinates)` in `coordinates[0]`.

Cleanup ob unmount ali spremembi `activeTrip` odstrani vse markerje in polyline sloje iz mape.

---

## `store/mapStore` · `store/uiStore`

* **`mapStore`** — hrani `activeTrip` (trenutno potovanje s stopi) in `clickedLocation` (zadnja kliknjena točka na mapi v GeoJSON formatu).
* **`uiStore`** — hrani `activeTab` levega panela; `setActiveTab('lokacija')` se proži ob kliku na mapo.

Nazaj:
- [Dokumentacija lastnosti](Dokumentacija-lastnosti)