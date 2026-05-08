# Feature: User
## Commit: SCRUM-67 User model(Luka Manfreda)

### model/User.kt
- Namen: Definira podatkovni model uporabnika v Kotlin aplikaciji, ki je usklajen z backend User modelom iz Node.js/MongoDB.
- Način: Model je implementiran kot Kotlin data class, kar omogoča enostavno ustvarjanje objektov, primerjavo instanc in serializacijo/deserializacijo JSON odgovorov iz backend API-ja.

```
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
```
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
```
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
```
suspend fun getAll(): Result<List<User>> =
    ApiService.get<UsersResponse>("api/users")
        .map { it.data }
```

create(user: User)
- Namen: Ustvarjanje novega uporabnika.
- Način: POST request na api/users z User objektom v body-ju.

```
suspend fun create(user: User): Result<User> =
    ApiService.post("api/users", user)
```

update(id: String, user: User)
- Namen: Posodobitev obstoječega uporabnika.
- Način: PUT request na api/users/{id} z novimi podatki.
```
suspend fun update(id: String, user: User): Result<User> =
    ApiService.put("api/users/$id", user)
```

delete(id: String)
- Namen: Brisanje uporabnika.
- Način: DELETE request na api/users/{id}.
```
suspend fun delete(id: String): Result<Unit> =
    ApiService.deleteNoBody("api/users/$id")
```
