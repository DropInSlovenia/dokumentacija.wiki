# feature scraper

## SCRUM-40 Skraper Visit Maribor(Luka Manfreda):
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

## SCRUM-43 Skraper Visit Postojna(Luka Manfreda):
Funkcija scrapePostojna() zbira podatke o dogodkih s spletne strani postojnsko.si in jih doda v seznam za prikaz v aplikaciji.

### 1. Pridobivanje seznama dogodkov
Selenium zažene brezglavni Chrome in naloži stran z dogodki. Ko se naložijo elementi .custom-div-block, Ksoup razčleni HTML in izlušči naslov ter povezavo do podrobnosti vsakega dogodka.

### 2. Obisk posamezne strani dogodka
Za razliko od scrapeMaribor(), kjer so bili vsi podatki na enem mestu, ta funkcija za vsak dogodek posebej obišče njegovo podrobnostno stran in počaka na element .template-info-single-content, iz katerega prebere datum.

Ker spletna stran ne navaja vedno letnice, funkcija kot privzeto vrednost uporabi tekoče leto (LocalDate.now().year). Razčlenjeni podatki se shranijo kot objekti Event in serializirajo v JSON.

### Uporaba:
Enako kot scrapeMaribor() — funkcija se kliče kot del backend opravila za periodično osveževanje podatkov.

