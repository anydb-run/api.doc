# lru

Et høyytelsesorientert generisk LRU-bibliotek for cachelagring implementert utelukkende i MoonBit, som støtter både Native- og Wasm-GC-mål.

Designet kombinerer en statisk indeksarray med indeksene til en dobbeltkoblet lenke og en lenke for gjenbruk av ledige plasser. Etter oppvarming utføres lesing, skriving og utskifting i amortisert konstant tid, uten hyppig allokering av nodeobjekter. Når poster skiftes ut, slettes eller kapasiteten reduseres, tømmes referansene til nøkkel-verdi-parene automatisk slik at GC kan frigjøre minnet raskt.

## Brukseksempel

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/lru",
}
```

Opprett en cache med fast kapasitet, hev treff ved oppslag og reserver utskiftingsplasser eksplisitt:

```moonbit
// Opprett en cache med en øvre kapasitetsgrense og skriv inn nøkkel-verdi-par
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Et treff ved lesing flytter posten til enden for nylig bruk, mens peek bevarer den opprinnelige rekkefølgen
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Før en ny post skrives inn, kan den eldste upåkalte posten skiftes ut på forhånd for å samle ekstern oppryddingskostnad
let pre_evict = cache.evict_if_full()
```

## Design og ytelse

- Underlaget vedlikeholder den dobbeltkoblede lenken med heltallsindekser i stedet for heap-peilere, noe som reduserer belastningen på GC-skanningen og forbedrer cachens lokalitet
- Lenken for ledige plasser samarbeider med indeksen `Map[K, Int]`, slik at `get`, `put` og `remove` alle har konstant tidskompleksitet
- Tilbyr `evict_if_full()` og `pop_lru()`, slik at overordnede lag (for eksempel cachelagring av forhåndskomprimerte PostgreSQL-setninger) synkront kan slå sammen meldinger om lukkede setninger med utskiftingen i én og samme nettverksrunde
- Støtter dynamisk justering av kapasiteten under kjøring (`resize`) og en deaktivert modus med null kapasitet

## Grensesnittsdokumentasjon

### Konstruksjon og kapasitetsavlesning

- `Lru(capacity)`: Oppretter en cache basert på det maksimale antallet poster; en kapasitet som ikke er positiv, deaktiverer cacheatferden automatisk
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: Avleser eller reduserer kapasiteten dynamisk; når grensen overskrides, returneres en liste over poster som er skiftet ut i LRU-rekkefølge

### Lesing, skriving og utskifting

- `get(key)` / `peek(key)` / `contains(key)`: Slår opp poster; bare `get` oppdaterer rekkefølgen etter nylig bruk
- `peek_mru()` / `peek_lru()`: Viser postene i starten og slutten uten å endre rekkefølgen
- `iter()`: Itererer gjennom nøkkel-verdi-parene i rekkefølge fra nylig bruk til eldst upåkalt
- `put(key, val)` / `get_or_insert(key, init)`: Skriver inn data eller initialiserer dem forsinket; når cachen er full, returneres det gamle nøkkel-verdi-paret som ble skiftet ut
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: Utfører presis utskifting, sletter en enkelt post eller tilbakestiller den interne lagringen

Se [lru](https://atomgit.com/anydb/api/tree/main/lru) for kildekode og tester.
