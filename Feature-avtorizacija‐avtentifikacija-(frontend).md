# Feature: Avtentifikacija + Avtorizacija (webApp)
## Commit: SCRUM-127 Zustand authStore + useAuth context (Maj Donko)

### store/authStore.ts
- Namen: Centralizirano hranjenje avtentifikacijskega stanja (npr. user, token, status prijave) v spletni aplikaciji.
- Način: Uporabi Zustand store, ki omogoča enostavno branje/pisanje stanja iz poljubnih komponent brez “prop drillinga”.

### context/useAuth.tsx
- Namen: Enostaven globalni dostop do auth logike (prijava, odjava, obnova seje) in stanja prek React contexta.
- Način: `useAuth` hook vrne trenutno auth stanje + funkcije, ki jih UI komponente uporabijo za zaščito strani ali prikaz uporabniških podatkov.
```ts
const { user, login, logout, register } = useAuth();
```

To pomeni, da UI komponente ne kličejo API-ja direktno, ampak uporabljajo skupen “auth layer”, kar zmanjša podvajanje kode in poenoti obravnavo napak.

## Commit: SCRUM-127 Zaščita /profile strani (Maj Donko)

### pages/profile.tsx ali app/profile/page.tsx
- Namen: Prepreči dostop do `/profile` strani neavtentificiranim uporabnikom.
- Način: Stran preveri stanje prijave (prek `useAuth` / `authStore`). Če uporabnik ni prijavljen, ga preusmeri na login (ali prikaže “access denied”).

To pomeni:
- prijavljen uporabnik → normalno vidi `/profile`
- neprijavljen uporabnik → preusmeritev / blokada dostopa

## Commit: SCRUM-125 axios instanca z request interceptorjem in response interceptorjem + branje/pisanje localStorage (Maj Donko)

### services/api/axiosInstance.ts
- Namen: Centralizirana Axios instanca za vse HTTP klice, z avtomatskim dodajanjem tokena in standardno obravnavo napak.
- Način:
  - request interceptor doda `Authorization` header (če je token shranjen)
  - response interceptor prestreže napake (npr. 401) in sproži logout / čiščenje session podatkov
  - localStorage se uporablja za “persist” seje (da refresh strani ne izbriše prijave)

Request interceptor
- Namen: Dodajanje tokena na vsak request brez ponavljanja v vsaki API funkciji.
- Način: Pred pošiljanjem requesta prebere token iz `localStorage` (ali iz store) in nastavi header.

Response interceptor
- Namen: Centralna obravnava napak (npr. potekel token).
- Način: Če backend vrne 401/403, se izbriše token in uporabnika odjavi ali preusmeri na prijavo.

localStorage
- Namen: Shranjevanje tokena / uporabniških podatkov lokalno.
- Način: Po uspešni prijavi se vrednosti zapišejo, ob odjavi se pobrišejo.

To pomeni, da:
- vsi API klici uporabljajo enako Axios konfiguracijo
- token se avtomatsko pripne
- aplikacija konsistentno reagira na “unauthorized”

Nazaj:
- [Dokumentacija lastnosti](Dokumentacija-lastnosti)