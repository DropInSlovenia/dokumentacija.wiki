# Feature server

## Commit: SCRUM-62 Kotlin streznik/axios(Luka Manfreda)

### Application.kt
- Namen: Zažene Ktor HTTP strežnik ki Node.js backendu poda podatke o mestih, krajih in dogodkih.
- Način: Uporabi embeddedServer(Netty, port = 8080) z routing blokom. Vsak endpoint pokliče ustrezno funkcijo iz ostalih datotek in vrne JSON odgovor. Strežnik se zažene neodvisno od Compose UI dela aplikacije, fun main() v tej datoteki je vstopna točka samo za strežnik.

### scraperWikipediaMesta.kt — scrapeCityDescriptionAsObject
- Namen: Pridobi opis mesta iz Wikipedije in ga vrne kot CityDescription objekt namesto da ga izpiše v konzolo.
- Način: Pokliče Wikipedia REST API z slugom mesta (npr. Maribor), parsira JSON odgovor in vrne CityDescription(city, description, url). Vrne null če mesto ni najdeno. Kliče jo Ktor endpoint /city/{slug}.

### GooglePlacesApi.kt — searchAsString
- Namen: Pokliče Google Places API in vrne JSON string ki ga Ktor posreduje naprej Node.js backendu.
- Način: Pošlje POST request na Google Places searchText endpoint z iskalnim nizom. Uporablja GOOGLE_PLACES_KEY iz .env prek EnvReader. Vrne JSON string ki ga Ktor endpoint /places?query= posreduje naprej brez parsiranja. Kliče se samo na zahtevo frontenda, ne avtomatsko.

Nazaj:
- [Dokumentacija lastnosti](Dokumentacija-lastnosti)