<html>
<body>
<!--StartFragment--><html><head></head><body><h1>DropInSlovenia – Projektna dokumentacija</h1>
<blockquote>
<p>Dobrodošli na Wiki strani projekta DropInSlovenia.<br>
Tukaj se nahaja vsa projektna dokumentacija: specifikacije, navodila za namestitev, primeri uporabe in dokumentacija implementiranih lastnosti.</p>
</blockquote>
<hr>
<h2>Navigacija</h2>

SEM BO SLA NAVIGACIJA KI BO VODILA DO OSTALIH PAGEOV, RECIMO DO TEGA KAR JE V NAVODILIH:
 NAVODILA ZA NAMESTITEV IN PRIJAVO V SISTEM (5 TOČK) 
KLJUČNI PRIMERI UPORABE (10 TOČK) 
DOKUMENTACIJA IZVEDENIH LASTNOST  (ANG. FEATURE) (10 TOČK) 

## 1. Projektne specifikacije

### 1.1 Namen projekta in ciljne skupine

Projekt DropInSlovenia je namenjen vsem, ki načrtujejo izlet ali potovanje po Sloveniji, tako domačim obiskovalcem kot tujim turistom. Ciljni uporabniki so posamezniki in skupine, ki iščejo informacije o destinacijah, nastanitvah, restavracijah in dogodkih na enem mestu, ne da bi morali brskati po številnih ločenih virih.

Potrebe ciljnih skupin vključujejo:
- hiter in pregleden dostop do informacij o točkah interesa (hoteli, restavracije, turistične znamenitosti) v posameznih mestih in regijah po Sloveniji,
- vpogled v aktualne dogodke na izbranih lokacijah,
- možnost shranjevanja in kasnejšega ogleda izbranih lokacij in dogodkov,
- pametna priporočila za uporabnike, ki nimajo vnaprej določene destinacije.

---

### 1.2 Opis rešitve

DropInSlovenia je spletna aplikacija z interaktivnim zemljevidom Slovenije, ki zgoraj opisane potrebe naslavlja na naslednje načine:

**Iskanje in odkrivanje:** Uporabnik lahko z iskalnikom ali neposredno na interaktivnem zemljevidu poišče informacije o izbranem kraju (npr. Ljubljana, Maribor, Bled). Aplikacija v realnem času prikaže podatke o hotelih, restavracijah in turističnih znamenitostih, pridobljene iz virov kot sta Google Places API in uradne turistične platforme.

**Aktualni dogodki:** Aplikacija prikazuje tekoče in prihajajoče dogodke v večjih mestih, kar uporabniku omogoča načrtovanje obiska glede na dogajanje na destinaciji.

**Pametna priporočila:** Uporabniki brez določene destinacije prejmejo predloge najbolj priljubljenih krajev in znamenitosti v Sloveniji (npr. Blejsko jezero, Postojnska jama).

**Osebni profil:** Vsak uporabnik si lahko v svojem profilu shrani priljubljene lokacije, hotele in dogodke ter jih kadarkoli ponovno ogleda, kar poenostavi načrtovanje bodočih izletov.

---

### 1.3 Funkcionalne zahteve

