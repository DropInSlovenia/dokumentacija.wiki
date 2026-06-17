# Feature: user
## Commit: SCRUM-91 User GET/POST/PUT/DELETE poizvedbe(Luka Manfreda)

### controllers/userController.js
- Namen: Obdelava HTTP zahtev za upravljanje uporabnikov (CRUD - create, read, update, delete).
- Način: Controller uporablja model User za komunikacijo z bazo in asyncHandler za centralizirano obravnavo napak pri asinhronih funkcijah. Vsi endpointi vračajo JSON odgovore v obliki { data: ... } oziroma ustrezno napako.

getUsers
- Namen: Pridobivanje seznama vseh uporabnikov.
- Način: Iz baze prebere vse dokumente iz kolekcije users in iz odgovora odstrani interno MongoDB polje __v z .select('-__v'). Rezultat vrne kot seznam uporabnikov.
Primer iz kode:
```
const users = await User.find().select('-__v');
res.json({ data: users });
```
Vrne response v obliki:
```
{
  "data": [
    {
      "_id": "687a...",
      "email": "test@test.com",
      "displayName": "Test User",
      "role": "admin",
      "isActive": true
    }
  ]
}
```

getUserById
- Namen: Pridobivanje posameznega uporabnika po ID-ju.
- Način: Poišče uporabnika prek User.findById(req.params.id).
- Če ID ni pravilnega MongoDB formata (CastError), vrne 400 INVALID_ID.
- Če uporabnik ne obstaja, vrne 404 NOT_FOUND.
- Če je najden, vrne podatke uporabnika.
```
user = await User.findById(req.params.id).select('-__v');
```

createUser
- Namen: Ustvarjanje novega uporabnika.
- Način: Iz req.body prebere podatke (email, displayName, passwordHash, role, isActive), ustvari nov User dokument in ga shrani v bazo. Ob uspehu vrne 201 Created skupaj z ustvarjenim uporabnikom.
```
const { email, displayName, passwordHash, role, isActive } = req.body;

const user = new User({
  email,
  displayName,
  passwordHash,
  role,
  isActive
});

await user.save();
```

updateUser
- Namen: Posodobitev obstoječega uporabnika.
- Najprej preveri veljavnost ID-ja in obstoj uporabnika.
- Nato posodobi samo dovoljena polja (email, displayName, profilePicture, role, isActive), če so podana v request bodyju.
- Po shranjevanju vrne posodobljen objekt uporabnika.
Posodabljanje:
```
allowed.forEach(field => {
  if (req.body[field] !== undefined) {
    user[field] = req.body[field];
  }
```
Shranjevanje:
```
await user.save();
res.json({ data: user });
```

deleteUser
- Namen: Brisanje uporabnika.
- Najprej preveri veljavnost ID-ja in obstoj uporabnika.
- Če uporabnik obstaja, ga izbriše z deleteOne().
- Ob uspehu vrne 204 No Content, brez response bodyja.
```
await user.deleteOne();
res.status(204).send();
```

### routes/users.js
- Namen: Definira API endpointe za delo z uporabniki.
- Način: Route file poveže HTTP metode in URL-je z ustreznimi funkcijami iz userController.js. Uporablja express.Router() za modularno ločitev routov.

Endpointi:
- GET /api/users Vrne seznam vseh uporabnikov.
- GET /api/users/:idVrne enega uporabnika glede na ID.
- POST /api/usersUstvari novega uporabnika.
- PUT /api/users/:idPosodobi obstoječega uporabnika.
- DELETE /api/users/:idIzbriše uporabnika.
- Route modul se izvozi z module.exports = router in se nato mounta v glavni Express konfiguraciji (npr. app.use('/api/users', usersRouter)).
Definicija endpointov v kodi:
```
router.get('/', getUsers);
router.get('/:id', getUserById);

router.post('/', createUser);

router.put('/:id', updateUser);

router.delete('/:id', deleteUser);
```

Nazaj:
- [Dokumentacija lastnosti](Dokumentacija-lastnosti)