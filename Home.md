# DropInSlovenia – Projektna dokumentacija
---
> Dobrodošli na Wiki strani projekta DropInSlovenia.  
> Tukaj se nahaja vsa projektna dokumentacija: specifikacije, navodila za namestitev, primeri uporabe in dokumentacija implementiranih lastnosti.
 
---
## Navigacija

- [Domov](Home)
- [Ključni primeri uporabe](Ključni-primeri-uporabe)
- [Navodila za namestitev in prijavo v sistem](Navodila-za-namestitev-in-prijavo-v-sistem)
- [Dokumentacija lastnosti](Dokumentacija-lastnosti)

## 1. Projektne specifikacije

### 1.1 Namen projekta in ciljne skupine

Projekt DropInSlovenia je namenjen vsem, ki načrtujejo izlet ali potovanje po Sloveniji, tako domačim obiskovalcem kot tujim turistom. Ciljni uporabniki so posamezniki in skupine, ki iščejo informacije o destinacijah, nastanitvah, restavracijah in dogodkih na enem mestu, ne da bi morali brskati po številnih ločenih virih.

Potrebe ciljnih skupin vključujejo:
- hiter in pregleden dostop do informacij o točkah interesa (hoteli, restavracije, turistične znamenitosti) v posameznih mestih in regijah po Sloveniji,
- vpogled v aktualne dogodke na izbranih lokacijah,
- možnost shranjevanja in kasnejšega ogleda izbranih lokacij in dogodkov,
- pametna priporočila za uporabnike, ki nimajo vnaprej določene destinacije.
- vodenje v živo med aktivnim izletom glede na GPS lokacijo uporabnika.

---

### 1.2 Opis rešitve

DropInSlovenia je spletna aplikacija z interaktivnim zemljevidom Slovenije, ki zgoraj opisane potrebe naslavlja na naslednje načine:

**Iskanje in odkrivanje:** Uporabnik lahko z iskalnikom ali neposredno na interaktivnem zemljevidu poišče informacije o izbranem kraju (npr. Ljubljana, Maribor, Bled). Aplikacija v realnem času prikaže podatke o hotelih, restavracijah in turističnih znamenitostih, pridobljene iz virov kot sta Google Places API in uradne turistične platforme.

**Aktualni dogodki:** Aplikacija prikazuje tekoče in prihajajoče dogodke v večjih mestih, kar uporabniku omogoča načrtovanje obiska glede na dogajanje na destinaciji.

**Pametna priporočila:** Uporabniki brez določene destinacije prejmejo predloge najbolj priljubljenih krajev in znamenitosti v Sloveniji (npr. Blejsko jezero, Postojnska jama).

**Osebni profil:** Vsak uporabnik si lahko v svojem profilu shrani priljubljene lokacije, hotele in dogodke ter jih kadarkoli ponovno ogleda, kar poenostavi načrtovanje bodočih izletov.

**Načrtovanje potovanj:** Prijavljeni uporabnik si sestavi lastno potovanje – določi mesta, postaje, hotele in restavracije po dnevih. Potovanje si shrani in ga kadarkoli uredi ali deli z drugimi.

**Vodenje v živo:** Ko pride dan izleta, aplikacija uporabnika vodi po načrtovani poti v realnem času. Glede na GPS lokacijo sproti izračunava razdaljo do naslednje postaje, ocenjeni čas prihoda in navodila za pot. Ko scraper zazna nove dogodke v bližini, uporabnik prejme obvestilo med samim izletom.

---

### 1.3 Funkcionalne zahteve

| ID | Funkcionalnost | Opis |
|----|---------------|------|
| F01 | Interaktivni zemljevid | Aplikacija prikazuje interaktivni zemljevid Slovenije, po katerem se uporabnik lahko pomika in izbira lokacije. |
| F02 | Iskanje destinacij | Uporabnik z iskalnikom poišče mesta, regije ali točke interesa po imenu. |
| F03 | Prikaz hotelov | Sistem prikaže nastanitve na izbrani lokaciji z osnovnimi informacijami (cena, ocene, kontakt). Podatki se pridobivajo iz Google Places API v realnem času. |
| F04 | Prikaz restavracij | Sistem prikaže restavracije in gostinske lokale v bližini izbrane destinacije. Podatki se pridobivajo iz Google Places API v realnem času. |
| F05 | Prikaz dogodkov | Sistem prikaže aktualne in prihajajoče dogodke v izbranem mestu v realnem času. Dogodki se pridobivajo s scraping-om turističnih platform. |
| F06 | Pametna priporočila | Za uporabnike brez določene destinacije sistem predlaga priljubljene kraje in znamenitosti v Sloveniji. |
| F07 | Shranjevanje v profil | Prijavljeni uporabnik si lahko shrani izbrane lokacije, hotele in dogodke v svoj osebni profil. |
| F08 | Pregled shranjenih vsebin | Uporabnik si kadarkoli ogleda seznam shranjenih lokacij in dogodkov v svojem profilu. |
| F09 | Integracija zunanjih virov | Sistem podatke pridobiva iz Google Places API in uradnih turističnih platform (npr. VisitMaribor.si). |
| F10 | Avtentikacija uporabnikov | Sistem omogoča registracijo in prijavo uporabnikov za dostop do osebnega profila. Sistem uporablja JWT access in refresh tokene. |
| F11 | Načrtovanje potovanj | Prijavljeni uporabnik ustvari lastno potovanje z več postajami, razporejenimi po dnevih in vrstnem redu. Potovanje je lahko javno ali zasebno. |
| F12 | Iskanje potovanj po bližini | Sistem omogoča iskanje javnih potovanj ki imajo postajo v bližini uporabnikove GPS lokacije. |
| F13 | Vodenje med izletom | Med aktivnim izletom aplikacija v živo izračunava razdaljo in navodila do naslednje postaje glede na trenutno GPS lokacijo uporabnika. |
| F14 | Obvestila o dogodkih v živo | Med aktivnim izletom uporabnik v realnem času prejme obvestilo ko sistem zazna nove dogodke v mestu kjer se nahaja. |
| F15 | Opis mesta | Sistem prikaže kratek opis izbranega mesta pridobljen iz Wikipedije. |


---



