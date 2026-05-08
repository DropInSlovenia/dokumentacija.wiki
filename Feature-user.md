# Feature: user
## Commit: SCRUM-91 User GET/POST/PUT/DELETE poizvedbe(Luka Manfreda)

### controllers/userController.js
- Namen: Obdelava HTTP zahtev za upravljanje uporabnikov (CRUD - create, read, update, delete).
- Način: Controller uporablja model User za komunikacijo z bazo in asyncHandler za centralizirano obravnavo napak pri asinhronih funkcijah. Vsi endpointi vračajo JSON odgovore v obliki { data: ... } oziroma ustrezno napako.

getUsers
- Namen: Pridobivanje seznama vseh uporabnikov.
- Način: Iz baze prebere vse dokumente iz kolekcije users in iz odgovora odstrani interno MongoDB polje __v z .select('-__v'). Rezultat vrne kot seznam uporabnikov.

getUserById
- Namen: Pridobivanje posameznega uporabnika po ID-ju.
- Način: Poišče uporabnika prek User.findById(req.params.id).
- Če ID ni pravilnega MongoDB formata (CastError), vrne 400 INVALID_ID.
- Če uporabnik ne obstaja, vrne 404 NOT_FOUND.
- Če je najden, vrne podatke uporabnika.

createUser
- Namen: Ustvarjanje novega uporabnika.
- Način: Iz req.body prebere podatke (email, displayName, passwordHash, role, isActive), ustvari nov User dokument in ga shrani v bazo. Ob uspehu vrne 201 Created skupaj z ustvarjenim uporabnikom.

updateUser
- Namen: Posodobitev obstoječega uporabnika.
- Najprej preveri veljavnost ID-ja in obstoj uporabnika.
- Nato posodobi samo dovoljena polja (email, displayName, profilePicture, role, isActive), če so podana v request bodyju.
- Po shranjevanju vrne posodobljen objekt uporabnika.

deleteUser
- Namen: Brisanje uporabnika.
- Najprej preveri veljavnost ID-ja in obstoj uporabnika.
- Če uporabnik obstaja, ga izbriše z deleteOne().
- Ob uspehu vrne 204 No Content, brez response bodyja.