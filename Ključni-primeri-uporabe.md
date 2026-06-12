# 3. Ključni primeri uporabe

Spodaj je pet najpogostejših načinov uporabe DropInSlovenia, izpeljanih neposredno iz namena projekta (gl. *1. Projektne specifikacije*). Vsak primer je zapisan kot navodilo (tutorial) in opisuje potek dela **od prijave do zaključene naloge**, po obrazcu:

> **Kaj uporabnik želi narediti → Koraki izvedbe → Rezultat**

Predpogoj: aplikacija teče in je odprta na [http://localhost:3001](http://localhost:3001) (gl. *2. Namestitev in prijava*).

---

## UC1 — Odkrivanje kraja in iskanje hotelov ter restavracij

**Kaj uporabnik želi narediti:** Za izbrano mesto (npr. Bled) na enem mestu videti nastanitve, restavracije in znamenitosti.

**Koraki izvedbe:**
1. Na zemljevidu v levem panelu odpri zavihek **Lokacija**.
2. V iskalnik vpiši ime kraja (npr. `Bled`) in ga potrdi — zemljevid se približa lokaciji.
3. Aplikacija pod iskalnikom prikaže kratek **opis mesta** (vir: Wikipedia) ter na zemljevidu označke za **hotele, restavracije in znamenitosti** (vir: Google Places, v realnem času).
4. Klikni posamezno označko za podrobnosti (ocena, cena, kontakt).

**Rezultat:** Uporabnik vidi pregled ponudbe izbranega kraja brez brskanja po ločenih virih.

> 📷 *Sem dodaj sliko: zemljevid Bleda z označkami hotelov/restavracij + odprta podrobnost.*

---

## UC2 — Ogled aktualnih dogodkov v mestu

**Kaj uporabnik želi narediti:** Preveriti, kaj se trenutno dogaja v mestu, ki ga namerava obiskati.

**Koraki izvedbe:**
1. V levem panelu odpri zavihek **Eventi (dogodki)**.
2. Izberi mesto s seznama (npr. Ljubljana, Maribor, Koper, Kranj, Postojna, Murska Sobota).
3. Sistem prikaže **tekoče in prihajajoče dogodke** z naslovom in datumom (vir: scraping turističnih platform).
4. Klikni dogodek za povezavo do izvirne strani.

**Rezultat:** Uporabnik dobi seznam aktualnih dogodkov in lahko obisk uskladi z dogajanjem.

> 📷 *Sem dodaj sliko: seznam dogodkov za izbrano mesto.*

---

## UC3 — Pametna priporočila in shranjevanje v profil

**Kaj uporabnik želi narediti:** Brez vnaprej določene destinacije dobiti predloge in si zanimive kraje shraniti za pozneje.

**Koraki izvedbe:**
1. *(neobvezna prijava za korak shranjevanja)* V levem panelu odpri zavihek **Predlogi**.
2. Sistem prikaže **priljubljene kraje in znamenitosti** (npr. Blejsko jezero, Postojnska jama); klik nanje približa zemljevid.
3. Pri izbrani lokaciji/dogodku klikni **Shrani** (ikona) — element se doda v tvoj profil.
4. Shranjene vsebine si kadarkoli ogledaš prek **uporabniškega menija → Profil**.

**Rezultat:** Uporabnik prejme personalizirane predloge in zgradi lasten seznam priljubljenih za prihodnje načrtovanje.

> 📷 *Sem dodaj sliki: zavihek Predlogi in stran Profil s shranjenimi vsebinami.*

---

## UC4 — Načrtovanje lastnega potovanja

**Kaj uporabnik želi narediti:** Sestaviti večdnevni izlet z izbranimi postajami v določenem vrstnem redu.

**Koraki izvedbe:**
1. Prijavi se in v desnem panelu odpri zavihek **Zasebna** → **Novo potovanje**.
2. Vpiši naslov in opis potovanja ter izberi, ali je **javno ali zasebno**.
3. Dodajaj **postaje** (mesta, hotele, restavracije, znamenitosti) in jih razporedi po **dnevih in vrstnem redu**.
4. Klikni **Shrani** — potovanje se prikaže na zemljevidu kot povezana pot med postajami.

**Rezultat:** Uporabnik ima shranjen načrt poti, ki ga lahko kadarkoli ureja ali deli z drugimi.

> 🎥 *Sem dodaj video: ustvarjanje potovanja od »Novo potovanje« do prikaza poti na zemljevidu.*

---

## UC5 — Vodenje v živo med izletom

**Kaj uporabnik želi narediti:** Med samim izletom slediti načrtovani poti in prejemati obvestila o dogodkih v bližini.

**Koraki izvedbe:**
1. Prijavi se in odpri shranjeno potovanje (zavihek **Zasebna** ali **Javna**).
2. Klikni **Začni vodenje** — brskalnik vpraša za dovoljenje za dostop do **lokacije (GPS)**; potrdi.
3. Aplikacija prek **WebSocket** povezave (`/live`) v realnem času izračunava **razdaljo do naslednje postaje, predviden čas prihoda in navodila za pot**.
4. Ko se približaš mestu, v katerem sistem zazna nove dogodke, prejmeš **obvestilo v živo**.
5. Ob prihodu na zadnjo postajo vodenje zaključiš s **Končaj**.

**Rezultat:** Uporabnik je voden po načrtovani poti v realnem času in sproti obveščen o aktualnem dogajanju — naloga (izlet) je zaključena.

> 🎥 *Sem dodaj video: aktivno vodenje z osvežujočo razdaljo/ETA in prikazom obvestila o dogodku.*

---

➡️ Za tehnične podrobnosti posameznih funkcionalnosti glej stran **Dokumentacija lastnosti**.
