# lru

Een hoogwaardige, generieke LRU-cachebibliotheek, volledig in MoonBit geïmplementeerd, die zowel Native- als Wasm-GC-targets ondersteunt.

De implementatie combineert een statische indexarray met een dubbel gelinkte lijst op basis van indices en een vrijelist voor hergebruik van lege slots. Na het opwarmen worden lezen, schrijven en verwijderen allemaal in gemiddeld constante tijd uitgevoerd, zonder frequente toewijzing van node-objecten. Bij het wissen, verwijderen of verkleinen van items worden de referenties naar sleutels en waarden automatisch opgeruimd, zodat de GC ze tijdig kan vrijgeven.

## Gebruiksvoorbeeld

Importeer in `moon.pkg`:

```moonbit
import {
  "anydb/api/lru",
}
```

Maak een cache met vaste capaciteit, verhoog de trefferkans en reserveer expliciet slots voor verwijderen:

```moonbit
// Maak een cache met een capaciteitslimiet aan en schrijf sleutel-waardeparen
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Een treffer bij het lezen verplaatst het item naar de meest recent gebruikte kant; `peek` behoudt de oorspronkelijke volgorde
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Voordat een nieuw item wordt geschreven, kan het minst recent gebruikte item alvast worden verwijderd om de overhead van externe opruiming te bundelen
let pre_evict = cache.evict_if_full()
```

## Ontwerp en prestaties

- Op het laagste niveau worden integer-indices in plaats van heap-pointers gebruikt om de dubbel gelinkte lijst te onderhouden, wat de scanlast voor de GC verlaagt en de cache-localiteit verbetert.
- De vrijelist en de `Map[K, Int]`-index zorgen samen ervoor dat `get`, `put` en `remove` allemaal een constante tijdcomplexiteit hebben.
- `evict_if_full()` en `pop_lru()` staan een bovenliggende laag (zoals de cache voor gecompileerde PostgreSQL-statements) toe om bij een verwijdering de berichten voor gesloten statements gelijktijdig in dezelfde netwerkronde te bundelen.
- Ondersteunt dynamische capaciteitsaanpassing tijdens de runtime (`resize`) en een modus waarin de cache bij een capaciteit van nul wordt uitgeschakeld.

## Interfacebeschrijving

### Constructie en capaciteitsopvraging

- `Lru(capacity)`: construeert een cache op basis van het maximale aantal items; een niet-positieve capaciteit schakelt het cachegedrag automatisch uit.
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: bevragen van de capaciteit of deze dynamisch verkleinen; wanneer de bovengrens wordt overschreden, worden de verwijderde items in LRU-volgorde geretourneerd.

### Lees-, schrijf- en verwijderoperaties

- `get(key)` / `peek(key)` / `contains(key)`: zoeken naar een item; alleen `get` werkt de meest recent gebruikte volgorde bij.
- `peek_mru()` / `peek_lru()`: bekijken van het eerste en laatste item zonder de volgorde te wijzigen.
- `iter()`: doorloopt de sleutel-waardeparen in volgorde van meest recent naar minst recent gebruikt.
- `put(key, val)` / `get_or_insert(key, init)`: schrijft een waarde of initialiseert deze traag; als de cache vol is, wordt het verwijderde oude sleutel-waardepaar geretourneerd.
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: verwijdert exact één item, verwijdert een enkel item of reset de interne opslag.

De broncode en tests zijn te vinden in [lru](https://atomgit.com/anydb/api/tree/main/lru).
