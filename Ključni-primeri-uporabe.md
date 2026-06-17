# 3. Ključni primeri uporabe

Spodaj je pet najpogostejših načinov uporabe DropInSlovenia. Vsak primer je zapisan kot navodilo (tutorial) in opisuje potek dela **od prijave do zaključene naloge**, po obrazcu:

> **Kaj uporabnik želi narediti → Koraki izvedbe → Rezultat**

Predpogoj: aplikacija teče in je odprta na [http://localhost:3001/app](http://localhost:3001/app) (gl. *2. Namestitev in prijava*). Za že nameščeno različico v živo glej naslov v navodilih za namestitev.

> ℹ️ V aplikaciji **ni iskalnika po imenu kraja** — lokacijo izbereš s **klikom na zemljevid** ali prek **priljubljenih destinacij** v zavihku *Predlogi*.

---

## UC1 — Odkrivanje kraja ter bližnjih hotelov, restavracij in znamenitosti

**Kaj uporabnik želi narediti:** Za izbrano mesto (npr. Bled) na enem mestu videti opis kraja ter bližnje nastanitve, restavracije in znamenitosti.

**Koraki izvedbe:**
1. V levem panelu odpri zavihek **Predlogi** in klikni eno od **priljubljenih destinacij** (Bled, Ljubljana, Piran, Postojna, Bohinj, Maribor). Zemljevid se približa, panel pa samodejno preklopi na zavihek **Lokacija**. *(Alternativa: klikni poljubno točko neposredno na zemljevidu.)*

<img width="1652" height="792" alt="Untitled" src="https://github.com/user-attachments/assets/79299ed9-f018-4ee9-a700-240e68b836d5" />

2. V zavihku **Lokacija** se prikaže kratek **opis kraja** (vir: Wikipedia) in seznam **bližnjih lokacij**, razvrščen po kategorijah: 🍽️ Restavracije, 🏨 Nastanitve, 🏛️ Muzeji, 🗿 Spomeniki & znamenitosti, 🌿 Narava & parki, ⛪ Cerkve, 🏰 Gradovi, 🚌 Prevoz (vir: **OpenStreetMap / Overpass**, v realnem času).

<img width="1535" height="784" alt="2" src="https://github.com/user-attachments/assets/723be911-7c40-4217-95e6-075493ecc0bc" />


3. Klikni posamezno lokacijo na seznamu — zemljevid se približa nanjo. Za prepoznane točke (POI) sistem prek **Google Places** prikaže dodatne podrobnosti (ocena, naslov).

<img width="1596" height="781" alt="3" src="https://github.com/user-attachments/assets/c4d546ad-9253-4d32-a372-96507aa65417" />


---

## UC2 — Ogled aktualnih dogodkov v mestu

**Kaj uporabnik želi narediti:** Preveriti, kaj se trenutno dogaja v mestu, ki ga namerava obiskati.

**Koraki izvedbe:**
1. V levem panelu odpri zavihek **Dogodki**.
2. Iz spustnega seznama izberi mesto (na voljo: **Ljubljana, Maribor, Koper, Kranj, Postojna, Murska Sobota**).
3. Sistem prikaže **dogodke** z naslovom in datumom (vir: scraping prek Kotlin servisa).
4. Klikni **»Več info →«** pri dogodku za povezavo do izvirne strani.

**Rezultat:** Uporabnik dobi seznam aktualnih dogodkov in lahko obisk uskladi z dogajanjem.

<img width="1600" height="784" alt="4" src="https://github.com/user-attachments/assets/e7e90a18-85ac-46eb-8b05-d71bf5d30f6c" />


---

## UC3 — Pregled predlogov in shranjevanje izleta v profil

**Kaj uporabnik želi narediti:** Brez vnaprej določene destinacije dobiti predloge ter si zanimiv (javni) izlet shraniti med svoja potovanja.

**Koraki izvedbe:**
1. V levem panelu odpri zavihek **Predlogi**. Sistem prikaže **priljubljene destinacije** (Bled, Ljubljana, Piran, Postojna, Bohinj, Maribor) in seznam **priljubljenih (javnih) izletov**; klik nanje približa zemljevid in prikaže pot.
2. Prijavi se (potrebno za shranjevanje).
3. V **desnem** panelu odpri zavihek **Javna**, poišči zanimiv izlet in klikni **»+ Shrani sebi«** — izlet se kopira med tvoja potovanja (zavihek **Moja**).
<img width="1648" height="796" alt="5" src="https://github.com/user-attachments/assets/7a934d6f-518f-4b35-aadb-413a35cfe893" />


4. Shranjena potovanja si kadarkoli ogledaš prek **uporabniškega menija** (avatar zgoraj desno) → **Profile**, kjer so navedena pod **»My trips«** (ali v desnem panelu pod **Moja**).

<img width="1535" height="792" alt="6" src="https://github.com/user-attachments/assets/54d13ef8-c624-4952-bee2-de2b626d07c3" />

---

## UC4 — Načrtovanje lastnega potovanja

**Kaj uporabnik želi narediti:** Sestaviti večdnevni izlet z izbranimi postajami v določenem vrstnem redu.

**Koraki izvedbe:**
1. Prijavi se in v **desnem** panelu odpri zavihek **Moja** → **»+ Novo potovanje«**.

<img width="1535" height="782" alt="7" src="https://github.com/user-attachments/assets/dceba172-47ea-4462-9dfe-3b562b6f1482" />

2. Vpiši **naslov** in **opis**, izberi **začetni in končni datum** ter s stikalom nastavi **🌍 Javno** ali **🔒 Zasebno potovanje**.

<img width="1535" height="784" alt="8" src="https://github.com/user-attachments/assets/e8c88aa3-0fae-4a5e-9f84-95386bd2aa76" />


3. **Klikni na zemljevid** za vsako postajo — odpre se obrazec za stop (ime mesta, čas prihoda/odhoda, **dan**, kategorija). Postaje tako razporediš po **dnevih in vrstnem redu**; vsako potrdiš z **»Dodaj stop«**.

<img width="1650" height="786" alt="9" src="https://github.com/user-attachments/assets/a09aeff8-62c9-4dac-8119-7ebef3213fd9" />


4. Klikni **»Ustvari potovanje«** — potovanje se prikaže na zemljevidu kot povezana pot med postajami.


<img width="1238" height="592" alt="image" src="https://github.com/user-attachments/assets/06d24b40-4d7b-4a03-9789-5c778fbbaf0b" />



---

## UC5 — Vodenje v živo med izletom

**Kaj uporabnik želi narediti:** Med samim izletom slediti načrtovani poti in spremljati razdaljo ter čas do naslednje postaje.

**Koraki izvedbe:**
1. Prijavi se in v desnem panelu (zavihek **Moja** ali **Javna**) izberi shranjeno potovanje.
2. Klikni **»🚀 Začni izlet«** — brskalnik vpraša za dovoljenje za dostop do **lokacije (GPS)**; potrdi. Vzpostavi se **WebSocket** povezava (`/live`).

<img width="590" height="494" alt="image" src="https://github.com/user-attachments/assets/e93dac08-1285-4718-b6f7-bdaf49a496e6" />


3. Spodaj se pojavi navigacijski panel: stanje **GPS signala**, **naslednji stop** z **razdaljo in predvidenim časom prihoda (ETA)** ter **navodilom za pot** — vse se sproti osvežuje.
4. Ko prispeš na postajo, jo označiš z **»✓ Obiskano«**; sistem nato računa pot do naslednje. *(Ob daljših etapah strežnik dodatno pripravi predloge bližnjih postankov.)*
5. Izlet zaključiš z **»✕ Končaj«**.

<img width="1535" height="786" alt="10" src="https://github.com/user-attachments/assets/41b27c47-6d41-4a62-9ca6-e41e69fa569f" />


**Rezultat:** Uporabnik je voden po načrtovani poti v realnem času in sproti vidi razdaljo/ETA — naloga (izlet) je zaključena.


<img width="1200" height="575" alt="12" src="https://github.com/user-attachments/assets/2e3c25b8-4007-4af3-b818-975f65e8803e" />



---

➡️ Za tehnične podrobnosti posameznih funkcionalnosti glej stran **Dokumentacija lastnosti**.
