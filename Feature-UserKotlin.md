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
