
# Feature: Types + Toast
## Commit: SCRUM-126 Dodatek tipov User, Stop, Trip in pomožnih funkcij toLat in toLon (Maj Donko)

### types/User.ts
- Namen: Tipizacija uporabnika (frontend model), usklajena z backend strukturo, da je delo z API response varno (TypeScript).
- Način: Definira se TypeScript tip ali interface `User` z ustreznimi polji.
```ts
export interface User {
  _id: string;
  email: string;
  displayName: string;
  profilePicture?: string | null;
  role?: 'user' | 'admin';
  isActive?: boolean;
  trips?: string[];
  createdAt?: string;
  updatedAt?: string;
}
```
### types/Stop.ts
- Namen: Tipizacija “Stop” entitete (npr. postaja/točka poti).
- Način: TypeScript tip/interface, uporabljen v UI in API layerju.
```ts
export interface Stop {
  _id?: string;
  city?: string;
  location?: {
    type: 'Point';
    coordinates: LonLat; // [longitude, latitude] !!
  };
  description?: string;
  dayNumber?: number;
  order?: number;
  arrivalTime?: string;   // "HH:mm"
  departureTime?: string; // "HH:mm"
  visitedAt?: string | null;
  tags?: string[];
  // samo med aktivno sejo
  isVisited?: boolean;
  isNext?: boolean;
}
```
### types/Trip.ts
- Namen: Tipizacija “Trip” entitete (npr. izlet/potovanje/route).
- Način: TypeScript tip/interface, uporabljen v UI komponentah, state-u in API klicih.
```ts
export interface Trip {
  _id: string;
  title: string;
  description?: string;
  owner?: User | string;
  stops: Stop[];
  tags?: string[];
  isPublic: boolean;
  viewCount?: number;
  durationDays?: number;
  startDate?: string; // YYYY-MM-DD
  endDate?: string;   // YYYY-MM-DD
  activeSession?: ActiveSession;
  createdAt?: string;
  updatedAt?: string;
}
```
###  utils/toLat.ts + utils/toLon.ts
- Namen: Pomožni funkciji za pretvorbo ali normalizacijo koordinat (latitude/longitude) v enoten format.
- Način: Funkciji sprejmeta vhod (npr. string/number) in vrneta numeric vrednost, pripravljeno za prikaz na zemljevidu ali pošiljanje v API.

To pomeni, da TypeScript “ujame” napake prej (compile time), UI pa dela s standardiziranimi podatki.

## Commit: SCRUM-126 Toast komponenta (Maj Donko)

### components/Toast.tsx
- Namen: Prikaz kratkih obvestil uporabniku (success/error/info), npr. po uspešnem shranjevanju ali ob API napaki.
- Način: Toast komponenta sprejme tip obvestila + sporočilo in se avtomatsko skrije po določenem času.
```ts
const { show, dismiss } = useToast()
const id = show({ type: 'success', message: 'Saved successfully' })  // Tip je lahko 'success', 'error' ali 'info'
// optional: dismiss(id) to close early
```

Primer uporabe:
- success: “User created”
- error: “Invalid credentials”
- info: “Loading…”

Nazaj:
- [Dokumentacija lastnosti](Dokumentacija-lastnosti)