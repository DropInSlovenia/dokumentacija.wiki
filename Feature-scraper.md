# Kazalo
 
- [Skraper Visit Maribor (Luka Manfreda)](#scrum-40-skraper-visit-mariborluka-manfreda)
- [Skraper Visit Postojna (Luka Manfreda)](#scrum-43-skraper-visit-postojnaluka-manfreda)
- [Skraper Visit Ljubljana (Matija Dukarić)](#scrum-39-skraper-visit-ljubljana-matija-dukarić)
- [Skraper Visit Koper (Matija Dukarić)](#scrum-41-skraper-visit-koper-matija-dukarić)
- [Skraper Visit Kranj (Maj Donko)](#scrum-42-scraper-visit-kranj-maj-donko)
- [Skraper Visit Murska Sobota (Maj Donko)](#scrum-44-scraper-visit-murska-sobota-maj-donko)
- [Pridobivanje opisa mesta Wikipedia API (Matija Dukarić)](#scrum-38-pridobivanje-opisa-mesta-wikipedia-api-matija-dukarić)

---

## SCRUM-40 Skraper Visit Maribor(Luka Manfreda)
Funkcija scrapeMaribor() je namenjena avtomatskemu zbiranju podatkov o dogodkih s spletne strani VisitMaribor.si.

### 1. Pridobivanje strani (Selenium + ChromeDriver)
Ker stran VisitMaribor.si vsebino nalaga dinamično z JavaScriptom, navaden HTTP klic ni zadosten. Funkcija zato zažene brezglavni (headless) Chrome brskalnik prek Selenium knjižnice, ki počaka, da se elementi .catalogue-item naložijo na strani, preden prebere HTML.

### 2. Razčlenjevanje vsebine (Ksoup)
* Pridobljeni HTML se razčleni s knjižnico Ksoup. Za vsak element .catalogue-item se izluščijo:
* naslov dogodka (.catalogue-item__title),
* datumi in časi začetka ter konca (.catalogue-item__date) z regularnimi izrazi za obliko d. M. yyyy in H:mm,
* povezava do podrobnosti dogodka z regularnim izrazom za href.

Razčlenjeni podatki se shranijo kot objekti tipa Event in serializirajo v JSON format z knjižnico kotlinx.serialization.

### Uporaba:
Funkcija se kliče kot del backend opravila za osveževanje podatkov o dogodkih. Izhodni JSON se posreduje naprej v bazo ali neposredno kot API odgovor frontendu.

---

## SCRUM-43 Skraper Visit Postojna(Luka Manfreda)
Funkcija scrapePostojna() zbira podatke o dogodkih s spletne strani postojnsko.si in jih doda v seznam za prikaz v aplikaciji.

### 1. Pridobivanje seznama dogodkov
Selenium zažene brezglavni Chrome in naloži stran z dogodki. Ko se naložijo elementi .custom-div-block, Ksoup razčleni HTML in izlušči naslov ter povezavo do podrobnosti vsakega dogodka.

### 2. Obisk posamezne strani dogodka
Za razliko od scrapeMaribor(), kjer so bili vsi podatki na enem mestu, ta funkcija za vsak dogodek posebej obišče njegovo podrobnostno stran in počaka na element .template-info-single-content, iz katerega prebere datum.

Ker spletna stran ne navaja vedno letnice, funkcija kot privzeto vrednost uporabi tekoče leto (LocalDate.now().year). Razčlenjeni podatki se shranijo kot objekti Event in serializirajo v JSON.

### Uporaba:
Enako kot scrapeMaribor() — funkcija se kliče kot del backend opravila za periodično osveževanje podatkov.

---

## SCRUM-39 Skraper Visit Ljubljana (Matija Dukarić)
 
Funkcija `scrapeLjubljana()` je namenjena avtomatskemu zbiranju podatkov o dogodkih s spletne strani visitljubljana.com.
 
### 1. Pridobivanje strani (Selenium + ChromeDriver)
 
Ker stran visitljubljana.com vsebino nalaga dinamično z JavaScriptom, navaden HTTP klic ni zadosten. Funkcija zato zažene brezglavni (headless) Chrome brskalnik prek Selenium knjižnice, ki počaka, da se elementi `ul.general-list li` naložijo na strani, preden prebere HTML.
 
### 2. Razčlenjevanje vsebine (Ksoup)
 
Pridobljeni HTML se razčleni s knjižnico Ksoup. Za vsak element `ul.general-list li` se izluščijo:
 
* naslov dogodka iz `h3 a`,
* povezava do podrobnosti dogodka — relativni `/`-poti se samodejno doda osnova `https://www.visitljubljana.com`,
* datum in časa začetka ter konca iz elementa `.event-date-location strong` z regularnimi izrazi za obliko `d. M. yyyy` in `H:mm`.
Razčlenjeni podatki se shranijo kot objekti tipa `Event` in serializirajo v JSON format z knjižnico `kotlinx.serialization`.
 
### Uporaba
 
Funkcija se kliče kot del backend opravila za osveževanje podatkov o dogodkih. Izhodni JSON se posreduje naprej v bazo ali neposredno kot API odgovor frontendu.
 
---
 
## SCRUM-41 Skraper Visit Koper (Matija Dukarić)
 
Funkcija `scrapeKoper()` zbira podatke o dogodkih s spletne strani visitkoper.si in jih doda v seznam za prikaz v aplikaciji.
 
### 1. Pridobivanje strani (Selenium + ChromeDriver)
 
Selenium zažene brezglavni Chrome in naloži stran z dogodki na `https://visitkoper.si/dogodki/`. Ko se naložijo elementi `.events-result-card`, Ksoup razčleni HTML in nadaljuje z izluščevanjem podatkov.
 
### 2. Razčlenjevanje vsebine (Ksoup)
 
Za vsak element `.events-result-card` se izluščijo:
 
* naslov in povezava do dogodka iz `a.events-result-card__title`,
* datum začetka in konca iz atributov `datetime` znotraj elementov `time` v `.events-result-card__date` — format `dd. MM. yyyy`,
* časa začetka in konca z regularnim izrazom za obliko `H:mm` iz elementa `.events-result-card__time`.
Za razliko od `scrapeLjubljana()`, kjer je datum enovit, ta funkcija obravnava tudi **večdnevne dogodke** — datum konca se prebere iz drugega `time` elementa in se v primeru odsotnosti nadomesti z datumom začetka.
 
Razčlenjeni podatki se shranijo kot objekti tipa `Event` in serializirajo v JSON format z knjižnico `kotlinx.serialization`.
 
### Uporaba
 
Enako kot `scrapeLjubljana()` — funkcija se kliče kot del backend opravila za periodično osveževanje podatkov. Izhodni JSON se posreduje naprej v bazo ali neposredno kot API odgovor frontendu.
 
---
## SCRUM-42 Scraper Visit Kranj (Maj Donko)

### composeApp/src/jvmMain/kotlin/org/dropinslovenia/desktop/mainScraper.kt
- Namen: Scrape dogodke iz `visitkranj.com`.
- Način:
  - Selenium `ChromeDriver` (headless)
  - počaka na `.jet-listing-grid__item`
  - iz HTML-ja parsira date/time + title + link
  - sestavi `Event` objekte in jih serializira v JSON


---

## SCRUM-44 Scraper Visit Murska Sobota (Maj Donko)

### composeApp/src/jvmMain/kotlin/org/dropinslovenia/desktop/mainScraper.kt
- Namen: Scrape dogodke iz `visitmurskasobota.si`.
- Način:
  - Selenium `ChromeDriver` (headless)
  - počaka na `.dogodki-col`
  - parsira datum v slovenskem formatu (npr. “30 april, 2026 ob 10:00”) in mapira mesece na številke
  - sestavi `Event` in serializira v JSON

---
## SCRUM-38 Pridobivanje opisa mesta (Wikipedia API) (Matija Dukarić)
 
Funkcija `scrapeCityDescription(citySlug: String)` pridobi kratek opis poljubnega mesta s Slovenskega Wikipedie in ga shrani kot strukturiran objekt.
 
### 1. Pridobivanje opisa (Ktor HTTP Client + Wikipedia REST API)
 
Za razliko od ostalih scraper funkcij, ki za dinamično vsebino potrebujejo Selenium, ta funkcija opravi navaden HTTP GET klic na Wikipedia REST API:
 
```
https://sl.wikipedia.org/api/rest_v1/page/summary/{citySlug}
```
 
Klic se izvede sinhrono z `kotlinx.coroutines.runBlocking` prek knjižnice `Ktor`.
 
### 2. Razčlenjevanje odgovora
 
Iz JSON odgovora se izlušči polje `extract`, ki vsebuje kratek besedilni povzetek članka. Rezultat se shrani kot objekt tipa `CityDescription` s polji:
 
* `city` — vhodni `citySlug` parameter,
* `description` — izluščeni povzetek iz Wikipedie,
* `url` — neposredna povezava do Wikipedia članka (`https://sl.wikipedia.org/wiki/{citySlug}`).
Objekt se serializira v JSON format z knjižnico `kotlinx.serialization`.
 
### Uporaba
 
Funkcija sprejme `citySlug` kot parameter (npr. `"Ljubljana"`, `"Koper"`, `"Oplotnica"`) in se kliče za pridobitev opisov mest, ki se prikažejo v aplikaciji ob podrobnostih destinacije. Ker gre za statičen REST API klic brez JavaScripta, ne potrebuje Seleniuma.

Nazaj:
- [Dokumentacija lastnosti](Dokumentacija-lastnosti)
