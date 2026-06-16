# 3. Ključni primeri uporabe

Spodaj je pet najpogostejših načinov uporabe DropInSlovenia, izpeljanih neposredno iz namena projekta (gl. *1. Projektne specifikacije*). Vsak primer je zapisan kot navodilo (tutorial) in opisuje potek dela **od prijave do zaključene naloge**, po obrazcu:

> **Kaj uporabnik želi narediti → Koraki izvedbe → Rezultat**

Predpogoj: aplikacija teče in je odprta na [http://localhost:3001/app](http://localhost:3001/app) (gl. *2. Namestitev in prijava*). Za že nameščeno različico v živo glej naslov v navodilih za namestitev.

> ℹ️ V aplikaciji **ni iskalnika po imenu kraja** — lokacijo izbereš s **klikom na zemljevid** ali prek **priljubljenih destinacij** v zavihku *Predlogi*.

---

## UC1 — Odkrivanje kraja ter bližnjih hotelov, restavracij in znamenitosti

**Kaj uporabnik želi narediti:** Za izbrano mesto (npr. Bled) na enem mestu videti opis kraja ter bližnje nastanitve, restavracije in znamenitosti.

**Koraki izvedbe:**
1. V levem panelu odpri zavihek **Predlogi** in klikni eno od **priljubljenih destinacij** (Bled, Ljubljana, Piran, Postojna, Bohinj, Maribor). Zemljevid se približa, panel pa samodejno preklopi na zavihek **Lokacija**. *(Alternativa: klikni poljubno točko neposredno na zemljevidu.)*
2. V zavihku **Lokacija** se prikaže kratek **opis kraja** (vir: Wikipedia) in seznam **bližnjih lokacij**, razvrščen po kategorijah: 🍽️ Restavracije, 🏨 Nastanitve, 🏛️ Muzeji, 🗿 Spomeniki & znamenitosti, 🌿 Narava & parki, ⛪ Cerkve, 🏰 Gradovi, 🚌 Prevoz (vir: **OpenStreetMap / Overpass**, v realnem času).
3. Klikni posamezno lokacijo na seznamu — zemljevid se približa nanjo. Za prepoznane točke (POI) sistem prek **Google Places** prikaže dodatne podrobnosti (ocena, naslov).

**Rezultat:** Uporabnik vidi pregled ponudbe izbranega kraja brez brskanja po ločenih virih.

> 📷 *Sem dodaj sliko: zavihek Lokacija za Bled z opisom in seznamom bližnjih lokacij po kategorijah.*

---

## UC2 — Ogled aktualnih dogodkov v mestu

**Kaj uporabnik želi narediti:** Preveriti, kaj se trenutno dogaja v mestu, ki ga namerava obiskati.

**Koraki izvedbe:**
1. V levem panelu odpri zavihek **Dogodki**.
2. Iz spustnega seznama izberi mesto (na voljo: **Ljubljana, Maribor, Koper, Kranj, Postojna, Murska Sobota**).
3. Sistem prikaže **dogodke** z naslovom in datumom (vir: scraping prek Kotlin servisa).
4. Klikni **»Več info →«** pri dogodku za povezavo do izvirne strani.

**Rezultat:** Uporabnik dobi seznam aktualnih dogodkov in lahko obisk uskladi z dogajanjem.

> 📷 *Sem dodaj sliko: zavihek Dogodki z izbranim mestom in seznamom dogodkov.*

---

## UC3 — Pregled predlogov in shranjevanje izleta v profil

**Kaj uporabnik želi narediti:** Brez vnaprej določene destinacije dobiti predloge ter si zanimiv (javni) izlet shraniti med svoja potovanja.

**Koraki izvedbe:**
1. V levem panelu odpri zavihek **Predlogi**. Sistem prikaže **priljubljene destinacije** (Bled, Ljubljana, Piran, Postojna, Bohinj, Maribor) in seznam **priljubljenih (javnih) izletov**; klik nanje približa zemljevid in prikaže pot.
2. Prijavi se (potrebno za shranjevanje).
3. V **desnem** panelu odpri zavihek **Javna**, poišči zanimiv izlet in klikni **»+ Shrani sebi«** — izlet se kopira med tvoja potovanja (zavihek **Moja**).
4. Shranjena potovanja si kadarkoli ogledaš prek **uporabniškega menija** (avatar zgoraj desno) → **Profile**, kjer so navedena pod **»My trips«** (ali v desnem panelu pod **Moja**).

**Rezultat:** Uporabnik prejme predloge in zgradi lasten seznam potovanj za prihodnje načrtovanje.

> 📷 *Sem dodaj sliki: zavihek Predlogi in stran Profile s shranjenimi potovanji.*

---

## UC4 — Načrtovanje lastnega potovanja

**Kaj uporabnik želi narediti:** Sestaviti večdnevni izlet z izbranimi postajami v določenem vrstnem redu.

**Koraki izvedbe:**
1. Prijavi se in v **desnem** panelu odpri zavihek **Moja** → **»+ Novo potovanje«**.
2. Vpiši **naslov** in **opis**, izberi **začetni in končni datum** ter s stikalom nastavi **🌍 Javno** ali **🔒 Zasebno potovanje**.
3. **Klikni na zemljevid** za vsako postajo — odpre se obrazec za stop (ime mesta, čas prihoda/odhoda, **dan**, kategorija). Postaje tako razporediš po **dnevih in vrstnem redu**; vsako potrdiš z **»Dodaj stop«**.
4. Klikni **»Ustvari potovanje«** — potovanje se prikaže na zemljevidu kot povezana pot med postajami.

**Rezultat:** Uporabnik ima shranjen načrt poti, ki ga lahko kadarkoli ureja, izbriše ali deli (če je javno).

> 🎥 *Sem dodaj video: ustvarjanje potovanja od »Novo potovanje« do prikaza poti na zemljevidu.*

---

## UC5 — Vodenje v živo med izletom

**Kaj uporabnik želi narediti:** Med samim izletom slediti načrtovani poti in spremljati razdaljo ter čas do naslednje postaje.

**Koraki izvedbe:**
1. Prijavi se in v desnem panelu (zavihek **Moja** ali **Javna**) izberi shranjeno potovanje.
2. Klikni **»🚀 Začni izlet«** — brskalnik vpraša za dovoljenje za dostop do **lokacije (GPS)**; potrdi. Vzpostavi se **WebSocket** povezava (`/live`).
3. Spodaj se pojavi navigacijski panel: stanje **GPS signala**, **naslednji stop** z **razdaljo in predvidenim časom prihoda (ETA)** ter **navodilom za pot** — vse se sproti osvežuje.
4. Ko prispeš na postajo, jo označiš z **»✓ Obiskano«**; sistem nato računa pot do naslednje. *(Ob daljših etapah strežnik dodatno pripravi predloge bližnjih postankov.)*
5. Izlet zaključiš z **»✕ Končaj«**.

**Rezultat:** Uporabnik je voden po načrtovani poti v realnem času in sproti vidi razdaljo/ETA — naloga (izlet) je zaključena.

> 🎥 *Sem dodaj video: aktivno vodenje z osvežujočo razdaljo/ETA in navodilom za pot.*

---

➡️ Za tehnične podrobnosti posameznih funkcionalnosti glej stran **Dokumentacija lastnosti**.
