<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Trips – Dokumentacija implementacije (Matija Dukarić)</h1>
<h2>Navigacija</h2>
<ul>
<li><a href="https://claude.ai/chat/5920d9af-25f2-475d-a6a2-c7ac13915efe#trips-model">Trips model</a></li>
<li><a href="https://claude.ai/chat/5920d9af-25f2-475d-a6a2-c7ac13915efe#trips-controller">Trips controller</a></li>
<li><a href="https://claude.ai/chat/5920d9af-25f2-475d-a6a2-c7ac13915efe#trips-router">Trips router</a></li>
</ul>
<hr>
<h2>Trips model</h2>
<p>Datoteka: <code>models/Trips.js</code></p>
<p>Definirana sta dva Mongoose schema — <code>stopSchema</code> za posamezno postajo in <code>tripSchema</code> za celotno potovanje.</p>
<h3>stopSchema – ena postaja na poti</h3>

Polje | Tip | Obvezno | Opis
-- | -- | -- | --
city | String | Da | Ime mesta
location | GeoJSON Point | Ne | Koordinate v formatu [longitude, latitude] z validacijo obsega. Neobvezno – controller (sanitizeStops) odstrani polje, če koordinate niso veljavne, da ne poruši 2dsphere indeksa
description | String | Ne | Opis postaje (hotel, restavracija, znamenitost...), privzeto ''
dayNumber | Number | Ne | Kateri dan potovanja, min 1, privzeto 1
order | Number | Ne | Vrstni red znotraj dneva, min 0, privzeto 0
arrivalTime | String | Ne | Ura prihoda v formatu HH:mm (npr. "09:00"), privzeto ''
departureTime | String | Ne | Ura odhoda v formatu HH:mm (npr. "12:30"), privzeto ''
visitedAt | Date | Ne | Kdaj je uporabnik obiskal to postajo. null = še ni bil. Nastavi WS mark_stop_visited
tags | [String] | Ne | Kategorije za ikone na zemljevidu, npr. ['hotel'], ['restaurant'], ['attraction']


<blockquote>
<p><strong>Opomba:</strong> <code>/nearby</code>, <code>/my</code> in <code>/:id/route/geojson</code> so definirani pred <code>/:id</code> — Express bi sicer te besede obravnaval kot vrednost za <code>:id</code> parameter.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># Trips – Dokumentacija implementacije (Matija Dukarić)

## Navigacija
- [[Trips model](https://claude.ai/chat/5920d9af-25f2-475d-a6a2-c7ac13915efe#trips-model)](#trips-model)
- [[Trips controller](https://claude.ai/chat/5920d9af-25f2-475d-a6a2-c7ac13915efe#trips-controller)](#trips-controller)
- [[Trips router](https://claude.ai/chat/5920d9af-25f2-475d-a6a2-c7ac13915efe#trips-router)](#trips-router)

---

## Trips model
Datoteka: `models/Trips.js`

Definirana sta dva Mongoose schema — `stopSchema` za posamezno postajo in `tripSchema` za celotno potovanje.

### stopSchema – ena postaja na poti

| Polje | Tip | Obvezno | Opis |
|-------|-----|---------|------|
| `city` | String | Da | Ime mesta |
| `location` | GeoJSON Point | Ne | Koordinate v formatu `[longitude, latitude]` z validacijo obsega. Neobvezno – controller (`sanitizeStops`) odstrani polje, če koordinate niso veljavne, da ne poruši 2dsphere indeksa |
| `description` | String | Ne | Opis postaje (hotel, restavracija, znamenitost...), privzeto `''` |
| `dayNumber` | Number | Ne | Kateri dan potovanja, min 1, privzeto `1` |
| `order` | Number | Ne | Vrstni red znotraj dneva, min 0, privzeto `0` |
| `arrivalTime` | String | Ne | Ura prihoda v formatu `HH:mm` (npr. `"09:00"`), privzeto `''` |
| `departureTime` | String | Ne | Ura odhoda v formatu `HH:mm` (npr. `"12:30"`), privzeto `''` |
| `visitedAt` | Date | Ne | Kdaj je uporabnik obiskal to postajo. `null` = še ni bil. Nastavi WS `mark_stop_visited` |
| `tags` | [String] | Ne | Kategorije za ikone na zemljevidu, npr. `['hotel']`, `['restaurant']`, `['attraction']` |

### tripSchema – celotno potovanje

| Polje | Tip | Obvezno | Opis |
|-------|-----|---------|------|
| `title` | String | Da | Naslov potovanja, 3–100 znakov |
| `description` | String | Ne | Opis potovanja, max 2000 znakov, privzeto `''` |
| `owner` | ObjectId | Ne | Referenca na User model. Nastavi se iz JWT; ni `required`, ker se user lahko izbriše, potovanje pa ostane (`null`) |
| `stops` | [stopSchema] | Da | Seznam postaj, obvezno vsaj ena |
| `tags` | [String] | Ne | Za filtriranje po kategorijah, npr. `['narava', 'gore', 'kultura']` |
| `isPublic` | Boolean | Ne | Javno ali zasebno potovanje, privzeto `true` |
| `viewCount` | Number | Ne | Števec ogledov, min 0. Frontend ga ne more spremeniti direktno |
| `durationDays` | Number | Ne | Ocenjena dolžina v dnevih, min 1, privzeto `1` |
| `startDate` | String | Ne | Datum začetka v formatu `YYYY-MM-DD`, privzeto `''` |
| `endDate` | String | Ne | Datum konca v formatu `YYYY-MM-DD`, privzeto `''` |
| `activeSession` | Object | Ne | Stanje aktivnega izleta (glej spodaj) |

> **Opomba:** `timestamps: false` – Mongoose **ne** ustvari `createdAt`/`updatedAt` samodejno.

#### activeSession – stanje aktivnega izleta

| Polje | Tip | Opis |
|-------|-----|------|
| `isActive` | Boolean | Ali je izlet trenutno v teku, privzeto `false` |
| `startedAt` | Date | Kdaj je bil izlet začet, privzeto `null` |
| `currentStopIndex` | Number | Indeks v stops arrayu (sortiranem po `dayNumber`, `order`). Frontend in backend ga skupaj uporabljata za določanje `nextStop` markerja, privzeto `0` |
| `travelProfile` | String | Profil za OSRM navigacijo: `'driving'` \| `'walking'` \| `'cycling'`, privzeto `'driving'` |

Nastavi WS `start_trip`, počisti WS `stop_trip`.

### Indeksi

| Indeks | Namen |
|--------|-------|
| `stops.location: '2dsphere'` | Omogoča `$near` in `$geoWithin` geospatial poizvedbe. Indeks se gradi samo na dokumentih, kjer `location` obstaja |
| `tags: 1` | Hitro filtriranje po tagih |
| `owner: 1` | Hitro iskanje lastnikovih potovanj |
| `isPublic: 1, startDate: -1` | Sestavljen indeks za javna potovanja sortirana po datumu začetka |

---

## Trips controller
Datoteka: `controllers/tripsController.js`

Vsebuje vso poslovno logiko. Router samo usmerja zahteve.

### Pomožne funkcije

#### `sanitizeStops(stops)`
Pred shranjevanjem odstrani `location` polje iz stopov, ki nimajo veljavnih koordinat (`[longitude, latitude]`). MongoDB 2dsphere indeks zavrne prazne koordinate `[]` — stop brez lokacije preprosto nima geospatial funkcionalnosti (near iskanje ga ne najde).

#### `enrichStops(trip)`
Med aktivno sejo (`activeSession.isActive = true`) doda izračunani polji `isVisited` in `isNext` na vsak stop. Ti polji se **ne shranjujeta v bazo** — sta computed vrednosti v odgovoru. Stopi se sortirajo po `dayNumber`, nato po `order`; `isNext` dobi stop, katerega indeks se ujema s `currentStopIndex` in ki še ni bil obiskan.

### Endpointne funkcije

| Funkcija | Opis |
|----------|------|
| `getTrips` | Seznam javnih potovanj s paginacijo (`?page`, `?limit`) in filtri. Admin z `?all=true` dobi vsa potovanja brez filtrov |
| `getNearby` | Geospatial iskanje z `$near`; parametri: `?lat`, `?lng`, `?radius` v metrih (privzeto 50 km), max 20 rezultatov |
| `getMyTrips` | Vsa potovanja prijavljenega userja (javna + zasebna), zahteva JWT, s paginacijo |
| `getTripById` | Eno potovanje z vidljivostno logiko. Med aktivno sejo vrne `enrichStops` z `isVisited`/`isNext` |
| `createTrip` | Ustvari potovanje; `owner` se nastavi iz JWT. Admin sme nastaviti katerokoli `owner`. Trip se doda v `user.trips` seznam |
| `updateTrip` | Uredi potovanje; samo lastnik ali admin. Admin sme dodatno spremeniti `owner` (prestavi lastništvo) |
| `deleteTrip` | Izbriši potovanje; samo lastnik ali admin. Trip se odstrani iz `user.trips` seznama. Vrne 204 |
| `getTripRouteAsGeoJSON` | Vrne pot med stopi kot GeoJSON FeatureCollection; kliče OSRM za vsak par sosednjih stopov vzporedno |

### Filtri za `getTrips`

| Query parameter | Opis |
|-----------------|------|
| `?page` | Stran (privzeto 1) |
| `?limit` | Rezultatov na stran (privzeto 10, max 50) |
| `?city` | Regex iskanje po `stops.city` (case-insensitive) |
| `?tags` | Filtriranje po tagih, vejicami ločeni seznam, npr. `?tags=gore,narava` |
| `?startFrom` | Potovanja ki se začnejo NA ali PO tem datumu (`YYYY-MM-DD`) |
| `?startTo` | Potovanja ki se začnejo NA ali PRED tem datumom (`YYYY-MM-DD`) |
| `?all=true` | **Samo admin** – vrne vsa potovanja brez filtrov |

### Dovoljena polja pri `updateTrip`

| Uporabnik | Dovoljena polja |
|-----------|----------------|
| Navaden user | `title`, `description`, `stops`, `isPublic`, `tags`, `durationDays`, `startDate`, `endDate` |
| Admin | Enako kot zgoraj + `owner` (prestavi lastništvo) |

Prepovedana polja (nikoli ne smejo biti spremenjena direktno): `viewCount`, `activeSession`

### `getTripRouteAsGeoJSON` – podrobnosti

Endpoint `GET /api/trips/:id/route/geojson?profile=driving` vrne GeoJSON FeatureCollection.

- Vidljivostna logika enaka kot `getTripById` (zasebna potovanja zahtevajo JWT lastnika ali admina)
- Stopi se sortirajo po `dayNumber`, nato `order`; brez veljavnih koordinat se izpustijo
- Zahteva vsaj 2 stopa z lokacijo; sicer vrne `422 NOT_ENOUGH_STOPS`
- Za vsak par sosednjih stopov naredi ločen OSRM klic vzporedno (`Promise.all`)
- Profil: `?profile=driving|walking|cycling`; privzeto `activeSession.travelProfile` ali `'driving'`
- Segmenti ki jih OSRM ne more izračunati se izpustijo (ne povzročijo napake)

Vsak segment Feature vsebuje:

| Property | Opis |
|----------|------|
| `segmentIndex` | Indeks segmenta (0, 1, 2, ...) |
| `fromCity` / `toCity` | Imeni mest |
| `fromVisited` / `toVisited` | Ali je stop že bil obiskan (za barvanje segmentov na frontendu) |
| `isCurrentLeg` | Ali je to aktivni segment (za navigacijo) |
| `distance` | Razdalja v metrih |
| `duration` | Čas v sekundah |

### Error kode

| Koda | HTTP | Opis |
|------|------|------|
| `NOT_FOUND` | 404 | Potovanje ne obstaja |
| `FORBIDDEN` | 403 | Nisi lastnik, ali zasebno potovanje brez pravic |
| `INVALID_ID` | 400 | Neveljaven MongoDB ObjectId format |
| `TOKEN_INVALID` | 401 | Neveljaven JWT pri zasebnem potovanju |
| `MISSING_COORDINATES` | 400 | `getNearby` – manjkata `?lat` ali `?lng` |
| `INVALID_COORDINATES` | 400 | `getNearby` – koordinate izven veljavnega obsega |
| `NOT_ENOUGH_STOPS` | 422 | `getTripRouteAsGeoJSON` – manj kot 2 stopa z lokacijo |
| `NO_TOKEN` | 401 | Manjka Authorization header pri `?all=true` |

---

## Trips router
Datoteka: `routes/trips.js`

Router registrira poti in middleware — vsa logika je v controllerju.

### Endpointi

| Metoda | Pot | Prijava | Controller funkcija |
|--------|-----|---------|---------------------|
| GET | `/api/trips` | Ne (`?all=true` zahteva admin JWT interno) | `getTrips` |
| GET | `/api/trips/nearby` | Ne | `getNearby` |
| GET | `/api/trips/my` | Da | `getMyTrips` |
| GET | `/api/trips/:id/route/geojson` | Pogojno | `getTripRouteAsGeoJSON` |
| GET | `/api/trips/:id` | Pogojno | `getTripById` |
| POST | `/api/trips` | Da | `createTrip` |
| PUT | `/api/trips/:id` | Da | `updateTrip` |
| DELETE | `/api/trips/:id` | Da | `deleteTrip` |

> **Opomba:** `/nearby`, `/my` in `/:id/route/geojson` so definirani pred `/:id` — Express bi sicer te besede obravnaval kot vrednost za `:id` parameter.