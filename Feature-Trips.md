# Trips – Dokumentacija implementacije (Matija Dukarić)
 
## Navigacija
- [Trips model](#commit-scrum-56-trips-model)
- [Trips controller](#commit-scrum-57-get-enpointi-in-crud-operacije)
- [Trips router](#Trips-router)
---
 
## Commit: SCRUM-56 Trips model
Datoteka: `models/Trips.js`
 
Definirana sta dva Mongoose schema — `stopSchema` za posamezno postajo in `tripSchema` za celotno potovanje.
 
### stopSchema – ena postaja na poti
 
| Polje | Tip | Opis |
|-------|-----|------|
| `city` | String | Ime mesta, obvezno |
| `location` | GeoJSON Point | Koordinate v formatu `[longitude, latitude]`, obvezno, z validacijo obsega |
| `description` | String | Opis postaje (hotel, restavracija, znamenitost...) |
| `dayNumber` | Number | Kateri dan potovanja |
| `order` | Number | Vrstni red znotraj dneva, začne od 0 |
 
### tripSchema – celotno potovanje
 
| Polje | Tip | Opis |
|-------|-----|------|
| `title` | String | Naslov potovanja, obvezno, 3–100 znakov |
| `description` | String | Opis potovanja, max 2000 znakov |
| `owner` | ObjectId | Referenca na User model, nastavi se iz JWT |
| `stops` | [stopSchema] | Seznam postaj, obvezno vsaj ena |
| `tags` | [String] | Za filtriranje po kategorijah, npr. `gore`, `kultura` |
| `isPublic` | Boolean | Javno ali zasebno potovanje |
| `viewCount` | Number | Števec ogledov, frontend ga ne more spremeniti direktno |
| `durationDays` | Number | Dolžina potovanja v dnevih |
| `createdAt` | Date | Nastavi Mongoose samodejno |
| `updatedAt` | Date | Nastavi Mongoose samodejno |
 
### Indeksi
 
| Indeks | Namen |
|--------|-------|
| `stops.location: '2dsphere'` | Omogoča `$near` in `$geoWithin` geospatial poizvedbe |
| `tags: 1` | Hitro filtriranje po tagih |
| `owner: 1` | Hitro iskanje lastnikovih potovanj |
| `isPublic: 1, createdAt: -1` | Sestavljen indeks za javna potovanja sortirana po datumu |
 
---
 
## Commit: SCRUM-57 GET enpointi in CRUD operacije
 Datoteka: `controllers/tripsController.js routes/trips.js`
 
Implementirana je vsa poslovna logika za upravljanje potovanj. Router samo usmerja zahteve, vsa logika je tukaj.
 
### Funkcije
 
| Funkcija | Opis |
|----------|------|
| `getTrips` | Seznam javnih potovanj s paginacijo (`?page`, `?limit`) in filtri (`?city`, `?tags`) |
| `getNearby` | Geospatial iskanje z `$near`, parametri: `?lat`, `?lng`, `?radius` v metrih, default 50km |
| `getMyTrips` | Vsa potovanja prijavljenega userja (javna + zasebna), zahteva JWT |
| `getTripById` | Eno potovanje z vidljivostno logiko – zasebna potovanja preveri JWT in lastništvo |
| `createTrip` | Ustvari potovanje, `owner` se nastavi iz JWT, nikoli iz telesa zahteve |
| `updateTrip` | Uredi potovanje, samo lastnik, bela lista dovoljenih polj |
| `deleteTrip` | Izbriši potovanje, samo lastnik, vrne 204 |
 
Dovoljena polja pri `updateTrip`: `title`, `description`, `stops`, `isPublic`, `tags`, `durationDays`  
Prepovedana polja: `owner`, `viewCount`, `createdAt`, `updatedAt`
 
### Error kode
 
| Koda | HTTP | Opis |
|------|------|------|
| `NOT_FOUND` | 404 | Potovanje ne obstaja |
| `FORBIDDEN` | 403 | Nisi lastnik ali zasebno potovanje brez pravic |
| `INVALID_ID` | 400 | Neveljaven MongoDB ObjectId format |
| `TOKEN_INVALID` | 401 | Neveljaven JWT pri zasebnem potovanju |
 
---
 
## Trips router
Datoteka: `routes/trips.js`
 
Router samo registrira poti in middleware — vsa logika je v controllerju.
 
### Endpointi
 
| Metoda | Pot | Prijava | Controller funkcija |
|--------|-----|---------|---------------------|
| GET | `/api/trips` | Ne | `getTrips` |
| GET | `/api/trips/nearby` | Ne | `getNearby` |
| GET | `/api/trips/my` | Da | `getMyTrips` |
| GET | `/api/trips/:id` | Pogojno | `getTripById` |
| POST | `/api/trips` | Da | `createTrip` |
| PUT | `/api/trips/:id` | Da | `updateTrip` |
| DELETE | `/api/trips/:id` | Da | `deleteTrip` |
 
> **Opomba:** `/nearby` in `/my` sta definirani pred `/:id` — Express bi sicer besedi "nearby" in "my" obravnaval kot vrednost za `:id` parameter.