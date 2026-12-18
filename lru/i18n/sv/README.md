# lru

Ett högpresterande generiskt LRU-cachebibliotek, helt implementerat i MoonBit, som stöder både Native- och Wasm-GC-mål.

Designen kombinerar en statisk indexarray med dubbellänkade listindikatorer och en återvinningslista för lediga platser. Efter uppvärmning utförs läsning, skrivning och eliminering med amorterad konstant tid, utan frekvent allokering av nodobjekt. Vid eliminering, radering eller minskning av antalet poster rensas referenserna till nycklar och värden automatiskt så att GC kan återvinna minnet i tid.

## Användningsexempel

Importera i `moon.pkg`:

```moonbit
import {
  "anydb/api/lru",
}
```

Skapa en cache med fast kapacitet, öka antalet träffar genom sökning och reservera explicit platser för eliminering:

```moonbit
// Skapa en cache med en övre kapacitetsgräns och skriv in nyckel-värde-par
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// En träff vid läsning flyttar posten till den nyligen använda änden, medan peek behåller den ursprungliga ordningen
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Innan en ny post skrivs kan den längst sedan använda posten elimineras i förväg för att slå samman externa rensningskostnader
let pre_evict = cache.evict_if_full()
```

## Design och prestanda

- I underliggande lagret ersätts heappekare med heltalsindex för att underhålla den dubbellänkade listan, vilket minskar belastningen på GC-skanningen och förbättrar cachens lokalitet
- Listan över lediga platser samarbetar med indexet `Map[K, Int]`, vilket ger `get`, `put` och `remove` konstant tidskomplexitet
- `evict_if_full()` och `pop_lru()` tillhandahålls, vilket gör det möjligt för överordnade komponenter (t.ex. PostgreSQL:s förkompileringssats-cache) att vid eliminering slå samman meddelanden om stängda satser i samma nätverksanrop
- Stöd för dynamisk kapacitetsjustering under körning (`resize`) samt inaktiveringsläge vid noll kapacitet

## Gränssnittsbeskrivning

### Konstruktion och kapacitetsfråga

- `Lru(capacity)`: Skapar en cache baserad på maximalt antal poster; icke-positiv kapacitet inaktiverar cache-beteendet automatiskt
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: Frågar ut eller minskar kapaciteten dynamiskt; när gränsen överskrids returneras en lista över poster som tagits bort i LRU-ordning

### Läs-, skriv- och borttagningsoperationer

- `get(key)` / `peek(key)` / `contains(key)`: Hittar poster; endast `get` uppdaterar senast-använd-ordningen
- `peek_mru()` / `peek_lru()`: Visar första respektive sista posten utan att ändra ordningen
- `iter()`: Itererar över nyckel-värde-par i ordning från senast använda till längst sedan använda
- `put(key, val)` / `get_or_insert(key, init)`: Skriver data eller initierar med fördröjning; när cachen är full returneras det borttagna gamla nyckel-värde-paret
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: Borttagning vid full kapacitet, radering av en enskild post eller återställning av den interna lagringen

Källkods- och testfiler finns i [lru](https://atomgit.com/anydb/api/tree/main/lru).
