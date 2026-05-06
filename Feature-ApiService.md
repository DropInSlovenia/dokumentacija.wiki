# Feature: desktop-structure
## Commit: SCRUM-69 - HTTP ApiService z OkHttp

---

## ApiService.kt
Centraliziran HTTP klient za komunikacijo z REST backendom. Uporablja OkHttp za HTTP klice in kotlinx.serialization za JSON serializacijo.

### Konfiguracija

```kotlin
val json = Json {
    ignoreUnknownKeys = true
    isLenient = true
    encodeDefaults = true
}
```

`baseUrl` se bere iz `.env` datoteke preko `EnvReader`:

```kotlin
val baseUrl: String by lazy {
    EnvReader.envVars["API_BASE_URL"]?.trimEnd('/')
        ?: error("API_BASE_URL not defined in .env")
}
```

OkHttp client s timeoutи:

```kotlin
val client: OkHttpClient = OkHttpClient.Builder()
    .connectTimeout(10, TimeUnit.SECONDS)
    .readTimeout(30,    TimeUnit.SECONDS)
    .writeTimeout(15,   TimeUnit.SECONDS)
    .build()
```

---

### Metode

**GET** — pridobi podatke z endpointa, deserializira JSON v tip `T`:
```kotlin
suspend inline fun <reified T> get(endpoint: String): Result<T>
```

**POST** — pošlje `Req` objekt kot JSON, vrne deserializiran `Res`:
```kotlin
suspend inline fun <reified Req, reified Res> post(endpoint: String, body: Req): Result<Res>
```

**PUT** — posodobi obstoječi vir, enaka struktura kot POST:
```kotlin
suspend inline fun <reified Req, reified Res> put(endpoint: String, body: Req): Result<Res>
```

**DELETE** — izbriše vir in vrne deserializiran odgovor:
```kotlin
suspend inline fun <reified T> delete(endpoint: String): Result<T>
```

**DELETE (no body)** — izbriše vir brez pričakovanega odgovora:
```kotlin
suspend fun deleteNoBody(endpoint: String): Result<Unit>
```

---

### Ključne odločitve
- Vse metode so `suspend` in tečejo na `Dispatchers.IO`
- Vsaka metoda vrne `Result<T>` — napake se ne throwajo, ampak se wrapajo
- `inline` + `reified` omogočata generično JSON deserializacijo brez reflection
- `deleteNoBody` je ločena metoda za endpointe ki vrnejo HTTP 204 (no content)