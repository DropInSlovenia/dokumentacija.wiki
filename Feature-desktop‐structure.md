# Feature: desktop-structure
## Commit: SCRUM-66 Navigacija in App.kt (Luka Manfreda)

---

## TripsScreen.kt
Začasni placeholder zaslon za "Trips", "User", "Scraper" in "Generator", ki se uporablja kot navigacijska destinacija.

```kotlin
package org.dropinslovenia.ui
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable

@Composable
fun TripsScreen() {
    Text("Trips – coming soon")
}
```

---

## App.kt — glavna navigacija + UI shell
Implementacija glavne navigacije z state-based pristopom (`remember { mutableStateOf }`).

### Sealed class Screen
Tipizirana navigacija brez string-based routinga. Vsak screen ima `label` in `icon`.

```kotlin
sealed class Screen(val label: String, val icon: ImageVector) {
    object Users: Screen("Users", Icons.Default.Person)
    object Trips: Screen("Trips", Icons.Default.Map)
    object Scraped: Screen("Scraper", Icons.Default.Search)
    object Generator: Screen("Generator", Icons.Default.Refresh)
}
```

### App() — layout in routing
Dvodelna struktura: levi sidebar + desni content panel.

```kotlin
when (currentScreen) {
    Screen.Users -> UsersScreen()
    Screen.Trips -> TripsScreen()
    Screen.Scraped -> ScraperScreen()
    Screen.Generator -> GeneratorScreen()
}
```

### SidebarItem
Interaktivni navigacijski element s conditional ripple efektom — selektiran element nima ripple efekta.

```kotlin
.clickable(
    interactionSource = interactionSource,
    indication = if (selected) null else ripple(),
    onClick = onClick
)
```

Nazaj:
- [Dokumentacija lastnosti](Dokumentacija-lastnosti)