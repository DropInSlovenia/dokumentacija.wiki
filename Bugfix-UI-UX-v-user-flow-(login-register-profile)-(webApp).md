# Bugfix: UI/UX v user flow (login/register/profile) (webApp)
## Branch: bugfix/UI-UX-in-user-flow-za-login-register-profile-popravki (Maj Donko)

---

## Commit: SCRUM-148 "Go to login" in "Go to register" gumba (Maj Donko)

### app/auth/login/page.tsx
- Namen: Omogoči uporabniku hitro navigacijo na register iz login strani.
- Način: doda sekundarni gumb **Go to Register** (`router.push("/auth/register")`).

### app/auth/register/page.tsx
- Namen: Omogoči uporabniku hitro navigacijo na login iz register strani.
- Način: doda sekundarni gumb **Go to Login** (`router.push("/auth/login")`).

---

## Commit: SCRUM-148 Popravek menija lebdečega profile gumba na mapi (Maj Donko)

### components/map/FloatingUserMenu.tsx
- Namen: Popravi UX, da floating menu na mapi pravilno pokaže akcije glede na to ali je user prijavljen.
- Način:
  - če je `user` prisoten: pokaže **Profile** + **Log out**
  - če `user` ni prisoten: pokaže **Log in** + **Register**
  - uporabi `router.push("/auth/login")` in `router.push("/auth/register")` za guest flow


---

## Commit: SCRUM-148 BAck gumb na user profilih in svojem profilu (Maj Donko)


### app/user/[userID]/page.tsx
- Namen: Doda “Back” gumb na public user profil strani.
- Način:
  - doda `handleBack -> router.back()`
  - back gumb je prisoten tudi v state-u **Loading** in **User not found**
  - layout spremeni v `relative`, da se back gumb pravilno pozicionira (absolute top-left)

### app/user/profile/page.tsx
- Namen: Doda “Back” gumb na “my profile” strani.
- Način:
  - doda `handleBack -> router.back()`
  - doda back gumb v header področje (absolute top-left) in wrapper nastavi na `relative`

Nazaj:
- [Dokumentacija lastnosti](Dokumentacija-lastnosti)
