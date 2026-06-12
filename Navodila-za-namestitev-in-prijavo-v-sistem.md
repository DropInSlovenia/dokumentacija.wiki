# 2. Navodila za namestitev in prijavo v sistem

Ta stran novemu uporabniku omogoči, da DropInSlovenia postavi in se prvič prijavi. Aplikacijo je mogoče pognati na dva načina: **(A) z Dockerjem** (priporočeno, najhitreje) ali **(B) ročno** za razvoj. Za samo *uporabo* rešitve zadošča možnost A.

---

## 2.1 Sistemske zahteve

| Komponenta | Za uporabo (Docker) | Za razvoj (ročno) |
|---|---|---|
| Operacijski sistem | Windows 10/11, macOS ali Linux | enako |
| Docker | Docker Desktop ≥ 24 | – |
| Node.js | – | ≥ 20 LTS + npm |
| Java (JDK) | – | JDK 17+ (za Kotlin/Ktor servis) |
| Brskalnik | Chrome / Firefox / Edge (zadnja različica) | enako |
| Dostop do interneta | da (Google Places, MongoDB Atlas, OSRM) | da |

> 📷 *Sem dodaj sliko: rezultat ukaza `docker --version` in `node --version` za potrditev namestitve.*

---

## 2.2 Pridobitev kode

Repozitorij vsebuje tri komponente: **frontend** (webApp), **backend** (backendProjekt) in **PrincipiProjekt/desktopApp** (Kotlin servis + administracija).

```bash
git clone <URL-repozitorija> DropInSlovenia
cd DropInSlovenia
```

---

## 2.3 Nastavitev okoljskih spremenljivk (`.env`)

V korenu projekta ustvari datoteko `.env` (predlogo najdeš v `backend/.env.example`). Ključne vrednosti:

```env
# Frontend
NEXT_PUBLIC_API_URL=http://localhost:3000
NEXT_PUBLIC_WS_URL=ws://localhost:3000/live

# Backend
PORT=3000
MONGODB_URI=mongodb+srv://<uporabnik>:<geslo>@<cluster>.mongodb.net/dropinslovenia
JWT_SECRET=<močna-skrivnost>
ACCESS_TOKEN_SECRET=<skrivnost-1>
REFRESH_TOKEN_SECRET=<skrivnost-2>
CORS_ORIGIN=http://localhost:3001
KOTLIN_SERVICE_URL=http://kotlin-server:8080

# Kotlin servis
GOOGLE_PLACES_KEY=<tvoj-Google-Places-API-ključ>
```

> ⚠️ Brez veljavnega `GOOGLE_PLACES_KEY` aplikacija deluje, a ne prikaže hotelov/restavracij. `MONGODB_URI` mora kazati na delujočo bazo (MongoDB Atlas ali lokalni Mongo).

---

## 2.4 Možnost A — zagon z Dockerjem (priporočeno)

Iz korena projekta:

```bash
docker compose up --build
```

Compose postavi vse tri storitve:

| Storitev | Vrata | Vloga |
|---|---|---|
| `kotlin-server` | 8080 | scraping (Wikipedia, dogodki) + Google Places |
| `backend` | 3000 | REST API + WebSocket `/live` |
| `frontend` | 3001 | spletni vmesnik |

Ko se v terminalu izpiše `Server listening on port 3000`, je sistem pripravljen.

➡️ **Odpri brskalnik na [http://localhost:3001](http://localhost:3001)**

> 🎥 *Sem dodaj kratek video: `docker compose up` do uspešnega zagona in odprtja strani.*

---

## 2.5 Možnost B — ročni zagon (za razvoj)

Odpri **tri** terminale:

```bash
# 1) Kotlin servis (scraper + Google Places), vrata 8080
cd PrincipiProjekt/desktopApp
./gradlew run          # Windows: .\gradlew.bat run

# 2) Backend (Node API), vrata 3000
cd backend
npm install
npm run dev

# 3) Frontend (Next.js), vrata 3001
cd frontend
npm install
npm run dev
```

Pri ročnem zagonu v `.env` nastavi `KOTLIN_SERVICE_URL=http://localhost:8080`.

---

## 2.6 Administracijska (namizna) aplikacija — neobvezno

Ista Kotlin koda v `PrincipiProjekt/desktopApp` vključuje **namizno administracijsko aplikacijo** (Compose Desktop) za upravljanje uporabnikov, potovanj in zagon scraperja:

```bash
cd PrincipiProjekt/desktopApp
./gradlew :composeApp:run
```

> 📷 *Sem dodaj sliko: glavno okno administracijske aplikacije (seznam uporabnikov / potovanj).*

---

## 2.7 Registracija in prijava

1. Odpri [http://localhost:3001](http://localhost:3001) in v meniju izberi **Registracija**.
2. Vnesi **e-pošto, geslo in prikazno ime (displayName)** ter potrdi.
3. Sistem te samodejno prijavi (izda *access* in *refresh* token, JWT) in te preusmeri na zemljevid.
4. Ob naslednjem obisku se prijaviš prek **Prijava** z e-pošto in geslom.

> 📷 *Sem dodaj sliki: obrazec za registracijo in obrazec za prijavo.*

**Brez prijave** so na voljo zemljevid, iskanje krajev, hoteli/restavracije, dogodki in priporočila. **Prijava** dodatno omogoča: shranjevanje v profil, načrtovanje potovanj in vodenje v živo.

### Težave pri prijavi

| Težava | Rešitev |
|---|---|
| »Napačen email ali geslo« | Preveri podatke; geslo je občutljivo na velike/male črke. |
| »Uporabnik s tem emailom že obstaja« | Uporabi **Prijava** namesto registracije. |
| Stran se ne naloži | Preveri, da tečejo vse tri storitve in da je `NEXT_PUBLIC_API_URL` pravilen. |

---

➡️ Nadaljuj na stran **[Ključni primeri uporabe](Kljucni-primeri-uporabe)**.
