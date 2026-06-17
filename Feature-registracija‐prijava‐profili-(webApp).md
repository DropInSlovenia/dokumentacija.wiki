# Feature: Registracija – Prijava – Profili (webApp)
## Branch: feature/registracija-prijava-profili (Maj Donko / MD20M)

## Commit: SCRUM-128 Login page (Maj Donko)
### app/auth/login/page.tsx
- Namen: Prijavna stran za uporabnika (vnos emaila in gesla).
- Način: Uporablja `useAuth()` hook za klic `login()` funkcije in `useRouter()` za preusmeritev po uspešni prijavi.

Inicialni redirect (če je user že prijavljen)
- Namen: Prepreči prikaz login strani prijavljenemu uporabniku.
- Način: `useEffect` kliče `getCurrentUser()` in ob obstoječem userju preusmeri na `/app`.

Submit prijave
- Namen: Izvede prijavo uporabnika.
- Način: `login({ email, password })` in po uspehu `router.push("/app")`.

---

## Commit: SCRUM-128 Register page (Maj Donko)
### app/auth/register/page.tsx
- Namen: Registracijska stran za nove uporabnike.
- Način: Uporablja `useAuth().register()` za POST na backend `/api/auth/register` in po uspehu preusmeri na `/app`.

Validacija
- Namen: Preveri pravilnost vnosa (email, displayName, geslo).
- Način: Lokalna validacija pred API klicem z error state-om in prikazom napak pod polji.

Primer:
- email mora ustrezati regexu
- displayName mora biti med 2 in 50 znakov
- geslo mora biti vsaj 6 znakov

Toast sporočila
- Namen: Feedback uporabniku.
- Način: `useToast().show()` prikaže success/error ob registraciji.

---

## Commit: auth fixes (Maj Donko)
### app/auth/login/page.tsx
- Namen: Popravi login flow in obravnavo napak.
- Način: Doda `isSubmitting` stanje (disable gumba), trim emaila, ter try/catch za prikaz error toast-a (npr. napačen email/geslo).

### app/user/profile/page.tsx
- Namen: Prepreči redirect na login, če je token prisoten (user pa še ni hydratan).
- Način: Doda `readToken()` check.

### hooks/useAuth.ts
- Namen: Robustnejši `getCurrentUser()` in normalizacija response payloadov.
- Način:
  - `normalizeUser` podpira `{ user: ... }` in `{ data: ... }`
  - `currentUserRequest` prepreči podvajanje več sočasnih `/api/auth/me` requestov
  - ob 401/403 počisti token in user state

### store/authStore.ts
- Namen: Popravi `fetchAndSetUser` da ne nastavi userja na null, če payload ni validen.
- Način: `setUser` se kliče samo, če `normalizeUser(data)` vrne validen user.

---

## Commit: SCRUM-129 Profile stran (Maj Donko)
### app/user/profile/page.tsx
- Namen: Profilna stran prijavljenega uporabnika (urejanje profila + prikaz "My trips").
- Način: 
  - uporablja `useAuth()` za user state + `getCurrentUser()`
  - uporablja `api` klient za PUT `/api/users/:id`, GET `/api/trips/my`, DELETE `/api/trips/:id`
  - uporablja `useToast()` za feedback in `useMapStore()` za izbiro tripa na zemljevidu

Edit profile form
- Namen: Uporabnik lahko spremeni email, displayName, profilePicture.
- Način: Local state `formState` se sinhronizira iz `user` v `useEffect`, submit pa kliče `handleSaveUser`.

handleSaveUser
- Namen: Shrani posodobitve profila.
- Način: PUT na `/api/users/${userId}` in potem `setUser(updatedUser)`.

My trips list
- Namen: Prikaže uporabnikove tripe, omogoča izbiro ali brisanje.
- Način: GET `/api/trips/my` ob load-u strani, render trip kartic z gumbi:
  - Izberi -> setActiveTrip(trip) + `router.push('/app')`
  - Briši -> DELETE `/api/trips/${tripId}` + odstranitev iz state

Resolving user (token-only flow)
- Namen: Če je token v localStorage, ampak user še ni v state-u, stran pridobi userja iz backend-a.
- Način: `isResolvingUser` + `getCurrentUser()`.

---

## Commit: SCRUM-129 Mali fix (Maj Donko)
### app/user/profile/page.tsx
- Namen: Popravi normalizacijo userja po PUT /api/users/:id.
- Način: Namesto fallback `{ ...user, ...payload }` se izvede `normalizeUser({ ...user, ...payload })`, da se ohrani pravilna struktura (npr. `_id`).

---

## Commit: SCRUM-129 Profile gumb na map strani (Maj Donko)
### app/app/page.tsx
- Namen: Doda “floating” uporabniški meni na map stran.
- Način: Rendera `FloatingUserMenu` skupaj z `MapWrapper`.

### components/map/FloatingUserMenu.tsx
- Namen: Hitri dostop do profila in odjave iz zemljevida.
- Način:
  - prebere `user`, `isReady`, `logout` iz `useAuth()`
  - UI dropdown meni (hover/click)
  - Profile -> `router.push('/user/profile')`
  - Logout -> `await logout()` + `router.push('/auth/login')`

### public/person.svg
- Namen: Ikona placeholderja profila, če uporabnik nima profilePicture.
- Način: SVG asset v `public/`.

---

## Commit: SCRUM-129 User profiles (Maj Donko)
### app/user/[userID]/page.tsx
- Namen: Javna uporabniška profilna stran (prikaz drugega uporabnika po ID).
- Način:
  - GET `/api/users/${userID}`
  - pobere embedded trips ali (če niso vključeni) fetch-a tripe prek `/api/trips/:id`
  - omogoča izbiro tripa -> setActiveTrip + preusmeritev na `/app`
  - uporablja `useToast()` za error/info

normalizeUser / normalizeTrips / normalizeTrip
- Namen: Normalizacija response payloadov backend-a (različne oblike).
- Način: Podpira `{ user: ... }`, `{ data: ... }` ali neposreden objekt.

Trip select flow
- Namen: Uporabnik izbere trip iz profila in ga odpre na mapi.
- Način: setActiveTrip(trip) + `router.push("/app")` + toast “Trip selected.”

---

## Commit: SCRUM-129 Skrit e-mail naslov (Maj Donko)
### app/user/[userID]/page.tsx
- Namen: Skrije email naslov na javnem profilu (UI/UX + privatnost).
- Način: Odstrani prikaz `profileUser.email` iz UI (ohrani ostale podatke profila).

Nazaj:
- [Dokumentacija lastnosti](Dokumentacija-lastnosti)
