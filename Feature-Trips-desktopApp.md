# Trips – Dokumentacija implementacije (Matija Dukarić)
 
## Navigacija
- [Trips model](#commit-scrum-74-trips-model)
- [TripRepository](#commit-scrum-75-trips--triprepository)
- [TripsScreen – lista in kartice](#commit-scrum-76-trips--lista-in-kartice)
- [TripFormScreen – obrazec dodaj in uredi](#commit-scrum-78-trips--obrazec-dodaj-in-uredi)
- [Pomožne komponente – Pickers](#pomožne-komponente--pickers)
- [Navigacija in App.kt](#navigacija-in-appkt)
---
 
## Commit: SCRUM-74 Trips model
Datoteka: `model/Trip.kt`
 
Definirani so vsi data razredi za trips domeno. Vsi so `@Serializable` za JSON komunikacijo z backendom.
 
### GeoPoint
 
GeoJSON Point format za geografske koordinate. MongoDB ga uporablja za geospatial poizvedbe (`$near`, `$geoWithin`).
 
| Polje | Tip | Opis |
|-------|-----|------|
| `type` | String | Vedno `"Point"` |
| `coordinates` | List\<Double\> | `[longitude, latitude]` – GeoJSON standard (ne latitude, longitude!) |
 
### ActiveSession
 
Stanje aktivnega izleta. Desktop app tega **ne nastavlja direktno** – samo bere za prikaz stanja. Nastavi WS `start_trip`, počisti WS `stop_trip`.
 
| Polje | Tip | Opis |
|-------|-----|------|
| `isActive` | Boolean | Ali je izlet trenutno v teku, privzeto `false` |
| `startedAt` | String? | Kdaj je bil izlet začet, privzeto `null` |
| `currentStopIndex` | Int | Indeks v stops arrayu, sortiranem po `dayNumber → order`, privzeto `0` |
| `travelProfile` | String | Profil za OSRM navigacijo: `"driving"` \| `"walking"` \| `"cycling"`, privzeto `"driving"` |
 
### Stop
 
Posamezna postaja na poti.
 
| Polje | Tip | Opis |
|-------|-----|------|
| `id` | String | Mapira na `_id` iz MongoDB |
| `city` | String | Ime mesta |
| `location` | GeoPoint | GeoJSON koordinate |
| `description` | String | Opis postaje |
| `dayNumber` | Int | Kateri dan potovanja, privzeto `1` |
| `order` | Int | Vrstni red znotraj dneva, privzeto `0` |
| `arrivalTime` | String | Ura prihoda `"HH:mm"`, privzeto `""` |
| `departureTime` | String | Ura odhoda `"HH:mm"`, privzeto `""` |
| `visitedAt` | String? | Kdaj je user obiskal postajo; `null` = še ni bil. Nastavi WS `mark_stop_visited` |
| `tags` | List\<String\> | Kategorije za ikone na zemljevidu, npr. `["hotel"]`, `["restaurant"]` |
| `isVisited` | Boolean | **Computed** – backend izračuna med aktivno sejo; ne shranjujemo v bazo |
| `isNext` | Boolean | **Computed** – backend izračuna iz `activeSession.currentStopIndex`; ne shranjujemo v bazo |
 
### OwnerSummary
 
Populate vrne samo `_id`, `displayName` in `profilePicture` – ne celoten User objekt.
 
| Polje | Tip | Opis |
|-------|-----|------|
| `id` | String | Mapira na `_id` |
| `displayName` | String | Prikazno ime lastnika |
| `profilePicture` | String? | URL profilne slike, opcijsko |
 
### Trip
 
Glavna entiteta – celotno potovanje.
 
| Polje | Tip | Opis |
|-------|-----|------|
| `id` | String | Mapira na `_id` |
| `title` | String | Naslov potovanja |
| `description` | String | Opis potovanja |
| `owner` | OwnerSummary? | Lastnik; `null` če user izbrisan |
| `stops` | List\<Stop\> | Seznam postaj |
| `tags` | List\<String\> | Tagi za filtriranje |
| `isPublic` | Boolean | Javno ali zasebno, privzeto `true` |
| `viewCount` | Int | Števec ogledov |
| `durationDays` | Int | Trajanje v dnevih, privzeto `1` |
| `startDate` | String | Datum začetka `"YYYY-MM-DD"`, privzeto `""` |
| `endDate` | String | Datum konca `"YYYY-MM-DD"`, privzeto `""` |
| `activeSession` | ActiveSession | Stanje aktivnega izleta; default vrednosti zagotavljajo da generator in TripFormScreen ne rabita sprememb |
 
### DTO razredi
 
#### CreateStop
DTO za ustvarjanje nove postaje – brez `id`, ker ga MongoDB generira samodejno. Polja `arrivalTime`, `departureTime` in `tags` so opcijska (privzeto `""`/`emptyList()`).
 
#### CreateTrip
DTO za ustvarjanje novega potovanja – brez `id`. Polje `owner` je `String?` (MongoDB ObjectId); `null` pomeni da backend vzame lastnika iz JWT.
 
---
 
## Commit: SCRUM-75 Trips – TripRepository
Datoteka: `repository/TripRepository.kt`
 
`object` singleton, ki skrbi za vso HTTP komunikacijo s backend trips API-jem. Prek `ApiService` (generičen HTTP klient).
 
### Privatni response wrapperji
 
Backend vedno vrne `{ data: [...] }` ali `{ data: {} }` – wrappani v lokalne data razrede:
 
| Razred | Opis |
|--------|------|
| `TripsResponse` | Za list endpoint: `{ data: List<Trip> }` |
| `TripResponse` | Za single endpoint: `{ data: Trip }` |
 
### Metode
 
| Metoda | HTTP | Endpoint | Opis |
|--------|------|----------|------|
| `getAll()` | GET | `api/trips?all=true` | Vrne vsa potovanja (admin flag, brez paginacije) |
| `create(trip)` | POST | `api/trips` | Ustvari novo potovanje; pretvori `Trip` v `CreateTrip` DTO |
| `update(id, trip)` | PUT | `api/trips/:id` | Posodobi obstoječe potovanje; pretvori v `CreateTrip` DTO |
| `delete(id)` | DELETE | `api/trips/:id` | Izbriše potovanje; backend vrne `204 No Content` |
 
### Privatna funkcija `Trip.toCreateDto()`
 
Extension funkcija na `Trip`, ki ga pretvori v `CreateTrip` DTO pred pošiljanjem na backend.
 
- Izpusti `_id`, `viewCount`, `activeSession` in ostala readonly polja
- Pretvori `List<Stop>` v `List<CreateStop>` (brez computed `isVisited`/`isNext`)
- `owner`: pošlje `owner.id` samo če je podan (generator/admin); sicer `null` in backend vzame iz JWT
---
 
## Commit: SCRUM-76 Trips – lista in kartice
Datoteka: `ui/TripsScreen.kt`
 
Glavni seznam zaslon za upravljanje potovanj z iskanjem, sortiranjem in filtri.
 
### Enumeracije
 
#### TripSortField
Definira po katerem polju se sortira lista. Isti vzorec kot `SortField` v `UsersScreen`.
 
| Vrednost | Opis |
|----------|------|
| `TITLE` | Sortiranje po naslovu (abecedno, case-insensitive) |
| `DURATION` | Sortiranje po trajanju (število dni) |
| `OWNER` | Sortiranje po imenu lastnika (`null` owner gre na konec) |
 
#### VisibilityFilter
Filtrira listo glede na vidnost.
 
| Vrednost | Opis |
|----------|------|
| `ALL` | Prikaži vsa potovanja |
| `PUBLIC` | Samo javna (`isPublic = true`) |
| `PRIVATE` | Samo zasebna (`isPublic = false`) |
 
### TripsScreen – state
 
| State | Tip | Opis |
|-------|-----|------|
| `trips` | List\<Trip\> | Surovi podatki iz API-ja |
| `isLoading` | Boolean | Prikaže `LoadingSpinner` med nalaganjem |
| `error` | String? | Prikaže `ErrorDialog` ob napaki |
| `deleteTarget` | Trip? | Potovanje čakajoče na brisanje; odpre `ConfirmDeleteDialog` |
| `query` | String | Iskalni niz; filtrira po naslovu in mestih postaj |
| `sortField` | TripSortField | Aktivno sortirano polje, privzeto `TITLE` |
| `sortAscending` | Boolean | Smer sortiranja; klik na aktiven gumb obrne smer |
| `visibilityFilter` | VisibilityFilter | Filter vidnosti, privzeto `ALL` |
| `tagFilter` | String | Filter po tagu; prazen string = ni filtra. Nastavi se s klikom na tag chip |
 
### Filtriranje in sortiranje (derivedStateOf)
 
Vrstni red operacij pri računanju `filtered`:
 
1. **Iskanje** – po `title` in `stops[*].city` (case-insensitive)
2. **Filter vidnosti** – `ALL` preskoči, `PUBLIC`/`PRIVATE` filtrirata po `isPublic`
3. **Filter po tagu** – ohrani samo izlete ki vsebujejo `tagFilter` (case-insensitive)
4. **Sortiranje** – po aktivnem `sortField`; `OWNER null` gre na konec liste
5. **Obrat** – `reversed()` če `sortAscending = false`
`derivedStateOf` zagotavlja da se `filtered` izračuna samo ko se katera od vhodnih vrednosti dejansko spremeni.
 
### Nalaganje
 
`LaunchedEffect(refreshKey)` – ponovi nalaganje vsakič ko se `refreshKey` inkrementira (po save/edit v `App.kt`).
 
### TripCard
 
Kartica potovanja v listi.
 
| Element | Opis |
|---------|------|
| Naslov + `PublicBadge` | Naslov (elipsa pri overflow) + zeleni/oranžni badge |
| Postaje z urami | `"Ljubljana 09:00–12:00 → Bled 14:00–18:00"`, format zgradi iz `arrivalTime`/`departureTime` |
| Lastnik + trajanje | `"by DisplayName"` in `"N days"` |
| Tag chipi | Max 3 prikazani; `+N` za ostale. Klikabilni – klik nastavi `tagFilter` |
| Edit / Delete gumbi | Edit → `onEditTrip(trip)`, Delete → odpre `ConfirmDeleteDialog` |
 
### Pomožne composable funkcije
 
| Funkcija | Opis |
|----------|------|
| `PublicBadge` | Zeleni `"Public"` / oranžni `"Private"` badge z ikono |
| `ClickableTagChip` | Tag chip z ripple efektom; ob kliku pokliče `onTagClick(tag)` |
 
---
 
## Commit: SCRUM-78 Trips – obrazec dodaj in uredi
Datoteka: `ui/TripFormScreen.kt`
 
Obrazec za ustvarjanje novega in urejanje obstoječega potovanja.
 
### TripFormScreen – state
 
| State | Tip | Opis |
|-------|-----|------|
| `isEdit` | Boolean | `true` če `existingTrip.id` ni `"NEW"` in ni prazen |
| `title` | String | Naslov, validiran (3–100 znakov) |
| `description` | String | Opis |
| `durationDays` | String | Trajanje v dnevih (String za TextField, pretvori v Int ob shranitvi) |
| `isPublic` | Boolean | Switch za javno/zasebno |
| `startDate` | String | Datum začetka `"YYYY-MM-DD"` |
| `endDate` | String | Datum konca `"YYYY-MM-DD"` |
| `tags` | List\<String\> | Seznam tagov; duplikati se ne dodajajo |
| `tagInput` | String | Vnosno polje za nov tag |
| `stops` | List\<Stop\> | Seznam postaj; ureja jih `StopsEditor` |
| `selectedOwner` | OwnerSummary? | Izbrani lastnik iz dropdowna; `null` = backend vzame iz JWT |
| `availableUsers` | List\<User\> | Vsi userji za owner dropdown; naloži ob inicializaciji |
| `isSaving` | Boolean | Onemogoči Save gumb med shranjevanjem |
| `error` | String? | Prikaže `ErrorDialog` ob API napaki |
| `titleError` | String? | Validacijska napaka za naslov |
| `durationError` | String? | Validacijska napaka za trajanje |
| `stopsError` | String? | Napaka če ni nobene postaje |
| `stopErrors` | Map\<Int, String\> | Validacijske napake po indeksu stopa |
 
### Validacija (`validate()`)
 
| Polje | Pravila |
|-------|---------|
| `title` | Obvezen, 3–100 znakov |
| `durationDays` | Mora biti število ≥ 1 |
| `stops` | Vsaj ena postaja |
| `stop.city` | Obvezno na vsakem stopu |
| `stop.arrivalTime` | Mora biti `HH:mm` ali prazen |
| `stop.departureTime` | Mora biti `HH:mm` ali prazen |
| `startDate` / `endDate` | Mora biti `YYYY-MM-DD` ali prazen |
 
### Sanitizacija (`sanitizeTime()`)
 
Pretvori nestroge vnose pred validacijo in shranjevanjem:
- `"9"` → `"09:00"` (samo ura brez minute)
- `"09:30"` → `"09:30"` (veljavni format, ohrani)
- neveljavna vrednost → `""` (zbriši)
### Shranjevanje (`save()`)
 
1. Pokliče `validate()` – če ne prestane, se ustavi
2. Sanitizira `arrivalTime`/`departureTime` na vseh stopih
3. Sestavi `Trip` objekt
4. Pokliče `TripRepository.update()` ali `TripRepository.create()` glede na `isEdit`
5. Ob uspehu pokliče `onSaved()` → App inkrementira `tripsRefreshKey`
### StopsEditor
 
Urejevalnik seznama postaj znotraj obrazca.
 
| Akcija | Opis |
|--------|------|
| Add Stop | Doda prazen stop na zadnji dan (`maxOfOrNull { dayNumber }`) z naslednjim `order` |
| Remove Stop | `filterIndexed` – odstrani stop po indeksu |
| Edit Stop | `StopRow` vrne cel posodobljen stop nazaj (`onStopChange`) |
 
### StopRow
 
Vrstica za en stop v `StopsEditor`.
 
| Element | Opis |
|---------|------|
| City TextField | Ob vnosu ≥ 2 znakov kliče Google Places API in prikaže `DropdownMenu` s predlogi |
| Izbira iz dropdowna | Nastavi `city` in `location` (GeoJSON koordinate) hkrati |
| Day TextField | Polje za `dayNumber` (ročni vnos) |
| Arrival/Departure | `TimePickerButton` iz `Pickers.kt` – odpre Material3 `TimePicker` dialog |
| Remove gumb | `Close` ikona, rdeča (`Error` barva) |
 
### Google Places Autocomplete (`fetchPlacesSuggestions`)
 
Suspend funkcija ki kliče Google Places API (`POST places:searchText`) in vrne seznam `PlaceSuggestion` (ime + koordinate).
 
| Parameter | Vrednost |
|-----------|----------|
| API ključ | `EnvReader.getGooglePlaces()` |
| FieldMask | `places.displayName`, `places.location` |
| Max rezultatov | 5 (`.take(5)`) |
| Fallback | Če koordinate niso na voljo → `GeoPoint(coordinates = emptyList())` |
 
### Owner Selector
 
`ExposedDropdownMenuBox` ki naloži vse userje iz `UserRepository.getAll()` ob inicializaciji. Opcija `"(brez lastnika – JWT user)"` nastavi `selectedOwner = null`. Admin sme prestaviti lastništvo na kateregakoli userja.
 
### RemovableChip
 
Tag chip z `×` gumbom za odstranitev iz seznama tagov v obrazcu.
 
---
 
## Pomožne komponente – Pickers
Datoteka: `ui/components/Pickers.kt`
 
### TimePickerButton
 
`OutlinedButton` ki ob kliku odpre Material3 `TimePicker` dialog (24-urni format).
 
| Parameter | Tip | Opis |
|-----------|-----|------|
| `label` | String | Prikazna oznaka, npr. `"From"` ali `"To"` |
| `time` | String | Trenutna vrednost `"HH:mm"` ali `""`; prikaže `"--:--"` če prazno |
| `onTimeSelected` | (String) -> Unit | Callback s formatiranim časom `"%02d:%02d"` |
 
Gumb "Počisti" v dialogu pokliče `onTimeSelected("")` – zbriše nastavljeni čas.
 
### DatePickerButton
 
`OutlinedButton` ki ob kliku odpre Material3 `DatePickerDialog`.
 
| Parameter | Tip | Opis |
|-----------|-----|------|
| `label` | String | Prikazna oznaka, npr. `"Start Date"` |
| `date` | String | Trenutna vrednost `"YYYY-MM-DD"` ali `""`; prikaže `"Izberi datum"` če prazno |
| `onDateSelected` | (String) -> Unit | Callback z datumom v formatu `"YYYY-MM-DD"` (LocalDate.toString()) |
 
Pretvori `"YYYY-MM-DD"` v epoch millis za `rememberDatePickerState`. Gumb "Počisti" pokliče `onDateSelected("")`.
 
---
 
## Navigacija in App.kt
Datoteka: `App.kt`
 
### Screen – sealed class
 
Definira vse možne zaslone v sidebar navigaciji.
 
| Screen | Ikona | Label |
|--------|-------|-------|
| `Screen.Users` | `Icons.Default.Person` | `"Users"` |
| `Screen.Trips` | `Icons.Default.Map` | `"Trips"` |
| `Screen.Scraped` | `Icons.Default.Search` | `"Scraper"` |
| `Screen.Generator` | `Icons.Default.Refresh` | `"Generator"` |
 
### App – navigacijski state
 
Upravlja dva nivoja navigacije:
 
| State | Tip | Opis |
|-------|-----|------|
| `currentScreen` | Screen | Aktivni glavni zaslon, privzeto `Screen.Users` |
| `editUser` | User? | `null` = lista; non-null = obrazec za urejanje userja |
| `editTrip` | Trip? | `null` = lista; non-null = obrazec za urejanje potovanja. Novo potovanje dobi `id = "NEW"` |
| `tripsRefreshKey` | Int | Inkrementira se po vsakem uspešnem save; sproži `LaunchedEffect` v `TripsScreen` da ponovi nalaganje |
 
Prioriteta prikaza: `editUser` > `editTrip` > aktivni `currentScreen`.
 
### SidebarItem
 
En navigacijski element v sidebaru.
- Aktivni element: svetlo modro ozadje (`BlueLight`), `SemiBold` tekst, brez ripple
- Neaktivni element: prozorno ozadje, normalen tekst, ripple ob kliku

Nazaj:
- [Dokumentacija lastnosti](Dokumentacija-lastnosti)