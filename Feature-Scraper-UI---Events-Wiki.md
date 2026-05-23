# Feature: Scraper UI + Events/Wiki (desktopApp)
## Branch: feature/Scraper-page (Maj Donko)

## Commit: SCRUM-80 ScraperRepository (Maj Donko)

### composeApp/src/jvmMain/kotlin/org/dropinslovenia/repository/ScraperRepository.kt
- Namen: Centraliziran “repository layer” za pridobivanje scraped dogodkov in Wikipedija opisa mesta prek API-ja.
- Način:
  - implementira `getEvents(city)` in `getWikipedia(city)`
  - uporablja `ApiService.get<...>(...)` in vrača `Result<T>`, da UI lahko enostavno upravlja uspeh/napake.


---

## Commit: SCRUM-81 Dogodki po mestih (Maj Donko)

### composeApp/src/jvmMain/kotlin/org/dropinslovenia/repository/ScraperRepository.kt
- Namen: Popravek/standardizacija endpointov za pridobivanje dogodkov in “city description”.
- Način:
  - `getEvents(city)` kliče `api/events/$city` in vrača `List<Event>`
  - `getWikipedia(city)` kliče `api/city/$city` in vrača `CityDescription`

### composeApp/src/jvmMain/kotlin/org/dropinslovenia/ui/ScraperScreen.kt
- Namen: UI ekran za prikaz dogodkov po izbranem mestu (desktop Compose).
- Način:
  - dropdown za izbiro mesta
  - gumb za pridobitev podatkov (klic `ScraperRepository.getEvents`)
  - prikaz list-e eventov (Card), datumov in klikabilen URL (odpre browser)
  - scrollbar + scroll state
  - pripravljena osnova za več “screenov” (Events/Wiki)

---

## Commit: SCRUM-82 Dodatek filtriranje in sortiranja dogodkov (Maj Donko)

### composeApp/src/jvmMain/kotlin/org/dropinslovenia/ui/ScraperScreen.kt
- Namen: Doda UX izboljšave za obdelavo večjega števila dogodkov.
- Način:
  - iskanje (search) po naslovu dogodka
  - filtriranje po datumu (DatePicker “Od/Do”)
  - sortiranje (po naslovu ali datumu) + toggle ascending/descending
  - `derivedStateOf` za “sortedAndFiltered” seznam

---

## Commit: SCRUM-83 Wikipedia tab (Maj Donko)

### composeApp/src/jvmMain/kotlin/org/dropinslovenia/ui/ScraperScreen.kt
- Namen: Doda Wiki screen in UI tab navigacijo (Dogodki/Wiki).
- Način:
  - `TabRow` z dvema taboma (Dogodki, Wiki)
  - Wiki screen omogoča:
    - vnos mesta
    - klic `ScraperRepository.getWikipedia(query)`
    - prikaz `CityDescription` (city, description) in gumb “Preberi več” (odpre URL)

---

## Commit: SCRUM-83 Small UI change (Maj Donko)

### composeApp/src/jvmMain/kotlin/org/dropinslovenia/ui/ScraperScreen.kt
- Namen: Manjša UI izboljšava za Wiki prikaz.
- Način: doda divider/ločnico za boljšo preglednost pri izpisu rezultatov in napak.
