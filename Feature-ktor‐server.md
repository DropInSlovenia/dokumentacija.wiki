# Feature ktor-server

## Commit: SCRUM-62 Kotlin streznik/axios(Luka Manfreda)

### services/kotlinBridge.js
- Namen: Centralizirana komunikacija z Kotlin strežnikom. Node.js backend sam ne izvaja scrapanja ali klicev na zunanje API-je, to dela Kotlin strežniku.
- Način: Prek axiosa kliče Kotlin HTTP strežnik na KOTLIN_SERVICE_URL (privzeto http://localhost:8080). Vsaka funkcija ustreza enemu Kotlin endpointu. Uporablja se z importom v controller: const { getCity, getPlaces, getEvents } = require('../services/kotlinBridge').

### controllers/kotlinController.js
- Namen: Obdelava HTTP zahtev za podatke ki prihajajo iz Kotlin strežnika, opisi mest, kraji in dogodki.
- Način: Vsak controller prebere parametre iz requesta, pokliče ustrezno funkcijo iz kotlinBridge in vrne odgovor. fetchPlaces vrne 400 če query parameter manjka. Uporablja se prek asyncHandlerja v routih.

### routes/kotlin.js
- Namen: Definira javne API endpointe prek katerih frontend dostopa do podatkov iz Kotlin strežnika.
- Način: Trije GET endpointi, vsak poveže URL z ustreznim controllerjem prek asyncHandlerja. Mountani so na /api v app.js.

Nazaj:
- [Dokumentacija lastnosti](Dokumentacija-lastnosti)