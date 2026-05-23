# Feature: Generator page
## Branch: feature/generator-page (Maj Donko)

## Commit: SCRUM-84 DataGenerator logika (Maj Donko)

### composeApp/build.gradle.kts
- Namen: Doda dependency za “faker” knjižnico.
- Način: doda `io.github.serpro69:kotlin-faker`.

### composeApp/src/jvmMain/kotlin/org/dropinslovenia/generator/DataGenerator.kt
- Namen: Uvede centralno logiko za generiranje testnih podatkov (userji, trips, stops) za desktop aplikacijo.
- Način:
  - `generateUser(...)` generira userja (id, name, email, password, role, createdAt/updatedAt)
  - `generateTrip(...)` generira trip + seznam stopov
  - helper `generateRandomDateTime(...)` za realistične date range
  - `main()` za quick local test output

---

## Commit: SCRUM-84 DataGenerator posodobljen da uporablja samo slovenska mesta (Maj Donko)

### composeApp/src/jvmMain/kotlin/org/dropinslovenia/generator/SlovenianCity.kt
- Namen: Seznam slovenskih mest z lat/lng koordinatami.
- Način: doda `data class SlovenianCity` + `slovenianCities` list.

### composeApp/src/jvmMain/kotlin/org/dropinslovenia/generator/DataGenerator.kt
- Namen: Stop generator naj uporablja slovenska mesta in realne koordinate (namesto random koordinat).
- Način:
  - `generateStop(filteredCities)` izbere mesto iz `slovenianCities` (ali iz filtriranega seznama)
  - `GeoPoint.coordinates` dobi `lat/lng` iz izbranega mesta

---

## Commit: SCRUM-85 Osnovno generiranje in prikazovanje uporabnikov (Maj Donko)

### composeApp/src/jvmMain/kotlin/org/dropinslovenia/ui/GeneratorScreen.kt
- Namen: UI ekran za generator + tab navigacija (Users/Trips).
- Način:
  - slider za število generiranih userjev
  - gumb "Generate" -> `DataGenerator.generateUser()`
  - tabela (DataTable) za prikaz rezultatov (ID, name, email, password, role, timestamps)

---

## Commit: SCRUM-85 Urejanje generiranih podatkov uporabnikov (Maj Donko)

### composeApp/src/jvmMain/kotlin/org/dropinslovenia/ui/GeneratorScreen.kt
- Namen: Nadgradi Users generator s časovnimi filtri in možnostjo ročnega urejanja vrednosti.
- Način:
  - DatePicker + TimePicker za “Od/Do” (LocalDateTime range)
  - generiranje userjev z `DataGenerator.generateUser(from, to)`
  - editable celice v tabeli (name/email/password/role)

---

## Commit: SCRUM-85 Generiranje in prikazovanje poti (trips) (Maj Donko)

### composeApp/src/jvmMain/kotlin/org/dropinslovenia/generator/DataGenerator.kt
- Namen: Trips generator dobi boljšo “story” vsebino + podporo za filtrirana mesta.
- Način:
  - `generateTrip(..., filteredCities)` in `generateStop(filteredCities)`
  - title/description postaneta bolj smiselna (npr. biome + opis poti skozi stops)

### composeApp/src/jvmMain/kotlin/org/dropinslovenia/ui/GeneratorScreen.kt
- Namen: Implementira TripsGeneratorScreen (prej placeholder).
- Način:
  - slider za število tripov
  - filter mest (chips) + scroll/scrollbar
  - DateTime range “Od/Do”
  - generiranje tripov z opcijskim `filteredCities`
  - tabela s podatki (title, description, owner, stops count, mesta, timestamps)

To pomeni, da generator sedaj podpira tudi “Trips” del in omogoča preview poti po izbranih slovenskih mestih.

---

## Commit: SCRUM-87 Dodajanje naključno generiranih uporabnikov in poti v bazo preko zaledja (Maj Donko)

### composeApp/src/jvmMain/kotlin/org/dropinslovenia/repository/TripRepository.kt
- Namen: Repository layer za CRUD nad trips endpointi (REST).
- Način:
  - `getAll()`, `create(trip)`, `update(id, trip)`, `delete(id)`
  - uporablja `ApiService` metode

### composeApp/src/jvmMain/kotlin/org/dropinslovenia/ui/GeneratorScreen.kt
- Namen: Omogoči “save to DB” iz generator UI-ja.
- Način:
  - `Shrani vse v bazo` (batch) za users in trips (z dialogom rezultatov)
  - per-row “Add” gumb shrani posamezen user/trip
  - hrani `isSaving`, `saveSuccessCount`, `saveErrors` in prikaže rezultat v `AlertDialog`

### composeApp/src/jvmMain/kotlin/org/dropinslovenia/App.kt
- Namen: Generator screen dobi callbacke za navigacijo po uspešnem shranjevanju.
- Način: `GeneratorScreen(onNavigateToUsers, onNavigateToTrips)`.

---

## Commit: SCRUM-87 Login uporabnika v .env in uporaba njegovega accessTokena v requestih (Maj Donko)

### composeApp/src/jvmMain/kotlin/org/dropinslovenia/config/EnvReader.kt
- Namen: Prebere auth kredenciale iz `.env`.
- Način:
  - `getAuthEmail()` (AUTH_EMAIL / fallback ključi)
  - `getAuthPassword()` (AUTH_PASSWORD / fallback ključi)

### composeApp/src/jvmMain/kotlin/org/dropinslovenia/api/ApiService.kt
- Namen: Avtentificirani requesti brez ročnega dodajanja tokena v vsaki metodi.
- Način:
  - `loginAndStoreToken()` naredi POST na `api/auth/login` in iz response izlušči accessToken
  - `ensureAccessToken()` poskrbi, da se login naredi samo enkrat (Mutex lock)
  - `authenticatedRequestBuilder(endpoint)` doda `Authorization: Bearer <token>`
  - vse `get/post/put/delete` metode uporabljajo authenticated builder

---

## Commit: SCRUM-87 Prilagoditev Trip modela za shranjevanje poti (Maj Donko)

### composeApp/src/jvmMain/kotlin/org/dropinslovenia/model/Trip.kt
- Namen: Uvede DTO-je za ustvarjanje trip/stop objektov brez Mongo `_id`.
- Način:
  - `CreateStop` (brez id)
  - `CreateTrip` (brez id + brez createdAt/updatedAt)

### composeApp/src/jvmMain/kotlin/org/dropinslovenia/repository/TripRepository.kt
- Namen: Popravi `create(trip)` da na backend pošlje pravilen DTO (brez `_id`), da MongoDB sam generira id-je.
- Način: preslika `Trip -> CreateTrip` (in `Stop -> CreateStop`) preden naredi POST.
