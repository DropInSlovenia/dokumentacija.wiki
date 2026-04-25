# Backend

## Commit: SCRUM-54 Token service JWT(Luka Manfreda)

Datoteka: services/tokenService.js
Servis upravlja z generiranjem in verificiranjem JWT tokenov. 

### Sistem uporablja dva ločena tokena:
* Access token je kratkoživeč (15 minut) in se uporablja za avtorizacijo vsakega API zahtevka. Pošilja se v Authorization headerju kot Bearer <token>.
* Refresh token je dolgoživeč (7 dni) in služi izključno za pridobitev novega access tokena brez ponovne prijave. Shranjen je v bazi podatkov pri uporabniku.
* Vsak token je podpisan s svojim ločenim secretom (ACCESS_TOKEN_SECRET, REFRESH_TOKEN_SECRET), ki sta generirana z crypto.randomBytes(64) in shranjena v .env.

### Funkcije:
* generateAccessToken(payload) — ustvari nov access token
* generateRefreshToken(payload) — ustvari nov refresh token
* verifyAccessToken(token) — verificira access token, vrže napako če je potekel ali neveljaven
* verifyRefreshToken(token) — verificira refresh token, vrže napako če je potekel ali neveljaven

## Commit: SCRUM-55 Tokens/JWT middleware(Luka Manfreda)

Datoteka: middleware/authMiddleware.js
Middleware zaščiti API endpointe tako, da preveri veljavnost access tokena pri vsakem zahtevku.
Potek delovanja:
* Middleware prebere token iz Authorization headerja v obliki Bearer <token>. Če headerja ni, vrne napako. Sicer token verificira s tokenService in v primeru uspeha doda dekodirane podatke uporabnika na req.user, kar omogoča nadaljnjim handlerom dostop do podatkov prijavljenega uporabnika.

### Error kode:
* NO_TOKEN — header manjka ali ni v pravilni obliki → frontend preusmeri na login
* TOKEN_EXPIRED — token je potekel → frontend pokliče /api/auth/refresh za nov token
* TOKEN_INVALID — token je ponarejen ali poškodovan → frontend preusmeri na login