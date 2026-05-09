# Feature: User
## Commit: SCRUM-67 User model(Luka Manfreda)

### model/User.kt
- Namen: Definira podatkovni model uporabnika v Kotlin aplikaciji, ki je usklajen z backend User modelom iz Node.js/MongoDB.
- Način: Model je implementiran kot Kotlin data class, kar omogoča enostavno ustvarjanje objektov, primerjavo instanc in serializacijo/deserializacijo JSON odgovorov iz backend API-ja.

```kotlin
@Serializable
data class User(
    @SerialName("_id")
    val id: String = "",
    @SerialName("displayName")
    val name: String = "",
    val email: String = "",
    val password: String = "",
    val role: String = "user",
    val isActive: Boolean = true,
    @Serializable(with = LocalDateTimeSerializer::class)
    val createdAt: LocalDateTime = LocalDateTime.now(),
    @Serializable(with = LocalDateTimeSerializer::class)
    val updatedAt: LocalDateTime = LocalDateTime.now()
)
```

To pomeni, da Kotlin aplikacija uporablja enako strukturo uporabnika kot backend in lahko brez dodatnih transformacij bere API response.

@Serializable
- Namen: Omogoča pretvorbo med Kotlin objektom in JSON formatom.
- Način: Uporablja knjižnico kotlinx.serialization, ki samodejno serializira in deserializira objekt pri HTTP komunikaciji z backendom.

Ko backend vrne JSON:
```
{
  "_id": "687ab123",
  "displayName": "Janez Novak",
  "email": "janez@test.com",
  "role": "admin",
  "isActive": true
}
```
se ta samodejno pretvori v Kotlin objekt:
```kotlin
User(
    id = "687ab123",
    name = "Janez Novak",
    email = "janez@test.com",
    role = "admin",
    isActive = true
)
```

## Commit: SCRUM-70 Users – UserRepository(Luka Manfreda)

### repository/UserRepository.kt
- Namen: Centraliziran dostop do users API endpointov iz Kotlin aplikacije.
- Način: Repository uporablja ApiService za HTTP klice in vrača Result<T> za konsistentno obravnavo uspeha in napak.

### UserResponse
- Namen: Mapiranje backend response strukture { data: [...] }.
- Način: Uporablja se kot wrapper za deserializacijo seznama uporabnikov.

Primer:
```kotlin
@Serializable
private data class UsersResponse(val data: List<User>)
```
Backend response:
```
{
  "data": [
    {
      "_id": "123",
      "displayName": "Ana",
      "email": "ana@test.com"
    }
  ]
}
```

getAll()
- Namen: Pridobitev vseh uporabnikov.
- Način: GET request na api/users, rezultat se mapira iz UsersResponse v List<User>.
```kotlin
suspend fun getAll(): Result<List<User>> =
    ApiService.get<UsersResponse>("api/users")
        .map { it.data }
```

create(user: User)
- Namen: Ustvarjanje novega uporabnika.
- Način: POST request na api/users z User objektom v body-ju.

```kotlin
suspend fun create(user: User): Result<User> =
    ApiService.post("api/users", user)
```

update(id: String, user: User)
- Namen: Posodobitev obstoječega uporabnika.
- Način: PUT request na api/users/{id} z novimi podatki.
```kotlin
suspend fun update(id: String, user: User): Result<User> =
    ApiService.put("api/users/$id", user)
```

delete(id: String)
- Namen: Brisanje uporabnika.
- Način: DELETE request na api/users/{id}.
```kotlin
suspend fun delete(id: String): Result<Unit> =
    ApiService.deleteNoBody("api/users/$id")
```

## Commit: SCRUM-71 Users – lista in kartice(Luka Manfreda)

# ui/UsersScreen.kt
- Namen: Prikaz vseh uporabnikov v UI kot seznam kartic z možnostjo iskanja, brisanja in (pripravljeno za) urejanje.
- Način: Zaslon uporablja Jetpack Compose state management + UserRepository za pridobivanje podatkov iz backend API-ja.

# State management
- Namen: Upravljanje UI stanja (loading, error, search, delete flow).
- Način: Uporablja remember { mutableStateOf(...) } in LaunchedEffect za inicialni fetch podatkov.

```kotlin
var users by remember { mutableStateOf<List<User>>(emptyList()) }
var isLoading by remember { mutableStateOf(true) }
var error by remember { mutableStateOf<String?>(null) }
var query by remember { mutableStateOf("") }
var deleteTarget by remember { mutableStateOf<User?>(null) }
```

Fetch uporabnikov
- Namen: Naloži seznam uporabnikov ob odprtju zaslona.
- Način: Kliče UserRepository.getAll() in nastavi UI state.

```kotlin
LaunchedEffect(Unit) {
    UserRepository.getAll()
        .onSuccess { users = it }
        .onFailure { error = it.message }
    isLoading = false
}
```

Table columns (UI prikaz)
- Namen: Definicija stolpcev za prikaz uporabnikov.
- Način: Uporablja custom TableColumn komponento.

```kotlin
TableColumn<User>(header = "Name", weight = 2f) {
    Text(it.name)
}
```

Email primer:
```kotlin
TableColumn<User>(header = "Email", weight = 2f) {
    Text(it.email)
}
```

Actions:
```kotlin
IconButton(onClick = { /* edit */ }) {
    Icon(Icons.Default.Edit, contentDescription = "Edit")
}

IconButton(onClick = { deleteTarget = user }) {
    Icon(Icons.Default.Delete, contentDescription = "Delete", tint = Error)
}
```

UI layout
- Namen: Prikaz search bar + tabela uporabnikov.
- Način: Column layout z spacingom.

Loading + tabela
- Namen: Prikaz loading stanja ali podatkov.
- Način: when blok.

```kotlin
when {
    isLoading -> LoadingSpinner()
    else -> DataTable(
        items = filtered,
        columns = columns
    )
}
```

Delete flow
- Namen: Brisanje uporabnika z potrditvenim dialogom.
- Način: ConfirmDeleteDialog + API call.

```kotlin
ConfirmDeleteDialog(
    itemName = user.name,
    onDismiss = { deleteTarget = null },
    onConfirm = {
        deleteTarget = null
        scope.launch {
            UserRepository.delete(user.id)
                .onSuccess {
                    users = users.filter { u -> u.id != user.id }
                }
                .onFailure { error = it.message }
        }
    }
)
```

Lazy / list rendering (koncept)
- Namen: Prikaz uporabnikov kot seznam (pripravljeno za kartice/LazyColumn strukturo).
- Način: UI uporablja filtered seznam kot vir podatkov za tabelo/kartice.

## Commit: SCRUM-72 Users – filtriranje in sortiranje(Luka Manfreda)

# ui/UserScreen.kt
- Namen: Omogoča iskanje po seznamu uporabnikov ter sortiranje po izbranem polju z možnostjo obrata smeri sortiranja.
- Način: Uporablja SearchBar za lokalno filtriranje in derivedStateOf za optimiziran izračun filtrirane/sortirane liste.

SearchBar (filtriranje)
- Namen: Filtriranje uporabnikov po imenu ali email naslovu.
- Način: Vrednost iskalnega polja se shranjuje v query, nato se lista lokalno filtrira brez ponovnega API klica.
```kotlin
var query by remember { mutableStateOf("") }

SearchBar(
    value = query,
    onValueChange = { query = it },
    placeholder = "Search users..."
)
```
Filtriranje:
```kotlin
val searched = users.filter {
    it.name.contains(query, ignoreCase = true) ||
    it.email.contains(query, ignoreCase = true)
}
```

To pomeni:
če uporabnik vpiše "ana" -> prikaže vse userje z imenom/emailom, ki vsebuje "ana"
iskanje ni občutljivo na velike/male črke (ignoreCase = true)

derivedStateOf
- Namen: Optimizacija izračuna filtrirane in sortirane liste.
- Način: Lista se ponovno izračuna samo, ko se spremeni users, query, sortField ali sortAscending.

SortField
- Namen: Definira po katerem polju se seznam sortira.
- Način: Enum predstavlja možna polja sortiranja.

```kotlin
enum class SortField { NAME, EMAIL, ROLE }
```
State:
```kotlin
var sortField by remember { mutableStateOf(SortField.NAME) }
var sortAscending by remember { mutableStateOf(true) }
```

Sortiranje liste
- Namen: Uredi filtrirano listo glede na izbrano polje.
- Način: Uporabi sortedBy, nato po potrebi obrne vrstni red.
```kotlin
val sorted = when (sortField) {
    SortField.NAME -> searched.sortedBy { it.name.lowercase() }
    SortField.EMAIL -> searched.sortedBy { it.email.lowercase() }
    SortField.ROLE -> searched.sortedBy { it.role.lowercase() }
}
```

Sort toolbar
- Namen: UI gumbi za izbiro polja sortiranja.
- Način: Klik na aktiven gumb obrne smer sortiranja, klik na drug gumb spremeni polje in resetira smer na naraščajoče.
```kotlin
if (sortField == field) sortAscending = !sortAscending
else {
    sortField = field
    sortAscending = true
}
```
Prikaz smeri:
```kotlin
val arrow = if (selected) if (sortAscending) " ↑" else " ↓" else ""
```
