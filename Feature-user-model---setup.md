# Feature: User model + osnova projekta (backend)
## Branch: feature/user (Maj Donko)

## Commit: SCRUM-49 Initial express and MVC setup (Maj Donko)

### (osnovna Express / MVC postavitev)
- Namen: Začetna postavitev Express strežnika in MVC strukture projekta.
- Način: Ustvari osnovne direktorije in entrypoint, da se logika lahko loči na `routes/`, `controllers/`, `models/`, `middleware/`, `services/`.

---

## Commit: SCRUM-49 Končana postavitev okolja - MongoDB integration, middleware, endpointi, placeholderji (Maj Donko)

### (več datotek / projektna postavitev)
- Namen: Dokončna povezava z MongoDB in dodana osnovna “infrastruktura” (middleware + endpointi).
- Način: Vključi povezavo na MongoDB ter osnovne routerje/middleware (placeholderji), ki so kasneje nadgrajeni v feature branchih.

---

## Commit: SCRUM-50 Izdelava user modela - model, password hashing, pasword comparison, findByEmail (Maj Donko)

### models/User.js
- Namen: Implementacija User modela v MongoDB (vključno z varnostjo gesel).
- Način:
  - schema definira osnovne user atribute (email, passwordHash, displayName, role, profilePicture, ...)
  - `pre('save')` hook hashira geslo
  - `comparePassword(candidatePassword)` primerja plaintext geslo z hashom
  - `findByEmail(email)` omogoča lookup userja po emailu
