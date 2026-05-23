# Feature: Navigacija (OSRM) + Nearby (Overpass)
## Branch: feature/napotki-bližnjeLOkacije (Maj Donko)

## Commit: SCRUM-65 Implementacija navodil za pot z uporabo OSRM API-ja. Vsebuje Rest route in API route (Maj Donko)

### services/osrmService.js
- Namen: Pridobi navigacijske poti (main + alternative) med koordinatami preko OSRM API-ja.
- Način:
  - normalizira profile (`car/walk` -> `driving/walking`) z `normalizeProfile`
  - sprejme koordinate kot `string` ali `array` in jih normalizira (`normalizeCoordinates`)
  - kliče OSRM endpoint `/route/v1/:profile/:coordinates` z `alternatives=true` in `steps=true`
  - OSRM rezultat pretvori v bolj berljiv format (distance/duration + instructioni)

### controllers/navigationController.js
- Namen: REST API endpoint za navigacijo.
- Način:
  - `GET /api/navigation/route?coordinates=lon,lat;lon,lat&profile=driving`
  - `POST /api/navigation/route` (enak payload v body)
  - obravnava napake:
    - `MISSING_COORDINATES`
    - `UNSUPPORTED_PROFILE`
    - `INVALID_COORDINATES` / `INVALID_COORDINATE`
    - `ROUTE_NOT_FOUND`

### routes/navigation.js
- Namen: Router za navigation endpoint.
- Način:
  - `router.get('/route', getRoute)`
  - `router.post('/route', getRoute)`

---

## Commit: SCRUM-92 Pridobitev bližnjih lokacij po kategorijah z uporabo Overpass API (Maj Donko)
Commit: https://github.com/DropInSlovenia/backend/commit/67d7f4b03c057adc58dbe6f3fd5a7669e69816dc

### services/nearbyPlacesService.js
- Namen: Pridobi bližnje lokacije (amenities) iz OpenStreetMap prek Overpass API.
- Način:
  - kategorije so definirane v `AMENITY_CATEGORIES` (restaurants, cafes, hotels, ...)
  - builda Overpass QL query glede na `lat/lon/radius/categories`
  - `fetchNearbyPlaces(...)` vrne normaliziran seznam rezultatov (tudi `distance_m` z haversine)
  - podpira fallback endpoint (če Overpass vrne 429/5xx/timeout)

### controllers/nearbyController.js
- Namen: REST endpointi za nearby funkcionalnost.
- Način:
  - `GET /api/nearby?lat=...&lon=...&radius=...&categories=...&sort=...`
  - `GET /api/categories` vrne seznam vseh podprtih kategorij

### routes/nearby.js
- Namen: Registracija poti za nearby endpoint.
- Način:
  - `router.get('/nearby', getNearby)`
  - `router.get('/categories', getCategories)`

### sockets/wsHandlers.js
- Namen: “Live” pošiljanje bližnjih lokacij preko websocketov.
- Način:
  - `config` message nastavi filtre (`radius`, `categories`, `min_moved`, `sort`, ...)
  - `location` message (lat/lon) sproži query in vrne `places`
  - session hrani `lastLat/lastLon` in uporablja `minMovedM`, da se ne pošilja query ob minimalnem premiku

To pomeni, da frontend lahko streama lokacijo in sproti dobiva “nearby places” brez konstantnih REST requestov.

### app.js
- Namen: Vključi nearby router v aplikacijo.
- Način: `app.use('/api', nearbyRouter)`.

---

## Commit: Komentarji (Maj Donko)

### controllers/navigationController.js / controllers/nearbyController.js / services/osrmService.js / services/nearbyPlacesService.js
- Namen: Izboljša berljivost in razlago endpointov ter helper funkcij.
- Način: Doda komentarje (opis query parametrov, supported profilov, flow navigacije).

---

## Commit: User file merge conflict resolve (Maj Donko)

### models/User.js
- Namen: Prepreči ponovno hashiranje gesla, če se `passwordHash` ni spremenil.
- Način: Guard v `pre('save')` hook-u:

```js
if (!this.isModified('passwordHash')) return;
```