## 2. Navodila za namestitev in prijavo v sistem

Ta stran novemu uporabniku omogoči, da DropInSlovenia postavi in se prvič prijavi. Aplikacijo je mogoče pognati na dva načina: **(A) z Dockerjem** (priporočeno, najhitreje) ali **(B) ročno** za razvoj. Za samo *uporabo* rešitve zadošča možnost A.

> 🌐 **Že nameščena različica (v živo):** če aplikacije ne želiš postavljati lokalno, je nameščena na produkcijskem strežniku (Azure VM) in dostopna na **[http://68.210.138.63:3001/app](http://68.210.138.63:3001/app)** (backend API teče na `http://68.210.138.63:3000`).

---

## 2.1 Sistemske zahteve

| Komponenta | Za uporabo (Docker) | Za razvoj (ročno) |
|---|---|---|
| Operacijski sistem | Windows 10/11, macOS ali Linux | enako |
| Docker | Docker Desktop ≥ 24 | – |
| Node.js | – | ≥ 20 LTS + npm (CI uporablja 22) |
| Java (JDK) | – | JDK 21 (za Kotlin/Ktor servis; kot v CI) |
| Brskalnik | Chrome / Firefox / Edge (zadnja različica) | enako |
| Dostop do interneta | da (Google Places, MongoDB Atlas, OSRM, OpenStreetMap) | da |

> Preveritev nameščenih orodij na lokalnem računalniku:
<img width="472" height="101" alt="Screenshot 2026-06-17 143131" src="https://github.com/user-attachments/assets/a87f54e5-d40f-4026-af75-c1b6566b648c"/>


---

## 2.2 Pridobitev kode

Repozitorij vsebuje tri komponente: **frontend** (Next.js), **backend** (Node API) in **PrincipiProjekt/desktopApp** (Kotlin servis + administracija).

```bash
git clone <URL-repozitorija> DropInSlovenia
cd DropInSlovenia
```

> ℹ️ Build konteksti v `docker-compose.yml` kažejo na mape `webApp/` (frontend), `backendProjekt/` (backend) in `PrincipiProjekt/desktopApp/` (Kotlin). Če uporabljaš Docker, poskrbi, da so repozitoriji klonirani pod temi imeni (ali ustrezno prilagodi `docker-compose.yml`).

---

## 2.3 Nastavitev okoljskih spremenljivk (`.env`)

V korenu projekta ustvari datoteko `.env`. Ključne vrednosti:

```env
# Frontend (Next.js)
NEXT_PUBLIC_API_URL=http://localhost:3000
# Odjemalec povezavi sam doda "/live" – tukaj NE pripiši poti.
NEXT_PUBLIC_WS_URL=ws://localhost:3000

# Backend (Node API)
PORT=3000
MONGODB_URI=mongodb+srv://<uporabnik>:<geslo>@<cluster>.mongodb.net/dropinslovenia
JWT_SECRET=<močna-skrivnost>
ACCESS_TOKEN_SECRET=<skrivnost-1>
REFRESH_TOKEN_SECRET=<skrivnost-2>
CORS_ORIGIN=http://localhost:3001
KOTLIN_SERVICE_URL=http://kotlin-server:8080   # ročni zagon: http://localhost:8080

# Kotlin servis (scraping + Google Places)
GOOGLE_PLACES_KEY=<tvoj-Google-Places-API-ključ>

# Namizna administracija (povezava na backend)
API_BASE_URL=http://kotlin-server:8080/
AUTH_EMAIL=<admin-email>
AUTH_PASSWORD=<admin-geslo>
```

> ⚠️ Brez veljavnega `GOOGLE_PLACES_KEY` aplikacija deluje, a ne prikaže dodatnih podrobnosti krajev (ocene, naslovi). `MONGODB_URI` mora kazati na delujočo bazo (MongoDB Atlas ali lokalni Mongo).
>
> 🔐 **Ne objavljaj prave `.env` datoteke** (gesla baze, JWT skrivnosti, API ključi). V repozitorij commitaj le predlogo brez pravih vrednosti.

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

➡️ **Odpri brskalnik na [http://localhost:3001](http://localhost:3001)** — koren te samodejno preusmeri na zemljevid **`/app`** ([http://localhost:3001/app](http://localhost:3001/app)).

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


---

## 2.7 Registracija in prijava

1. Odpri [http://localhost:3001/app](http://localhost:3001/app). V **uporabniškem meniju** (avatar zgoraj desno) izberi **Register**.
2. Vnesi **e-pošto, geslo in prikazno ime (displayName)** ter potrdi.
3. Sistem te samodejno prijavi (izda *access* in *refresh* token, JWT) in te vrne na zemljevid.
4. Ob naslednjem obisku se prijaviš prek avatarja → **Log in** z e-pošto in geslom.

> 
<img width="762" height="575" alt="Screenshot 2026-06-17 144225" src="https://github.com/user-attachments/assets/37f39007-cb7a-4c0c-a940-0c8bb59fa335" />
<img width="737" height="617" alt="Screenshot 2026-06-17 144246" src="https://github.com/user-attachments/assets/6037bd4c-27e7-4b14-a94b-72be228bdf60" />


**Brez prijave** so na voljo zemljevid, pregled krajev, hoteli/restavracije, dogodki in predlogi. **Prijava** dodatno omogoča: shranjevanje potovanj v profil, načrtovanje potovanj in vodenje v živo.

### Težave pri prijavi

| Težava | Rešitev |
|---|---|
| »Napačen email ali geslo« | Preveri podatke; geslo je občutljivo na velike/male črke. |
| »Uporabnik s tem emailom že obstaja« | Uporabi **Log in** namesto registracije. |
| Stran se ne naloži | Preveri, da tečejo vse tri storitve in da je `NEXT_PUBLIC_API_URL` pravilen. |

---
Domov:
- [Domov](Home)

Prejšnja stran:
- [Ključni primeri uporabe](Ključni-primeri-uporabe)

Naslednja stran:
- [Navodila za namestitev in prijavo v sistem](Navodila-za-namestitev-in-prijavo-v-sistem)




