# lru

Et højtydende generisk LRU-cachelagringsbibliotek implementeret udelukkende i MoonBit, som understøtter både Native- og Wasm-GC-mål.

Det kombinerer en statisk indeksarray med indeks til en dobbeltkædet liste samt en ledig slotkæde til genindvinding. Efter opvarmning udføres læsning, skrivning og udfasning med amortiseret konstant tid uden hyppig allokering af nodeobjekter. Ved udfasning, sletning eller reduktion af kapaciteten tømmes nøgle-værdi-referencer automatisk, så GC kan genindvinde dem hurtigt.

## Brugseksempel

Importér i `moon.pkg`:

```moonbit
import {
  "anydb/api/lru",
}
```

Opret en cache med fast kapacitet, forbedr træfsprocenten ved opslag og reserver eksplicit slots til udfasning:

```moonbit
// Opret en cache med en øvre kapacitetsgrænse, og skriv nøgle-værdi-par ind
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Et træf ved læsning flytter elementet til enden for senest brugte; peek bevarer den oprindelige rækkefølge
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Før et nyt element skrives ind, kan det længst ubrugte element udfases på forhånd for at samle omkostningerne ved ekstern oprydning
let pre_evict = cache.evict_if_full()
```

## Design og ydeevne

- På lavt niveau erstattes heap-peglere i den dobbeltkædede liste med heltalsindekser, hvilket reducerer belastningen på GC-scanningen og forbedrer cachens lokalitet.
- Kombinationen af en ledig slotkæde og indekset `Map[K, Int]` sikrer, at `get`, `put` og `remove` alle har konstant tidskompleksitet.
- `evict_if_full()` og `pop_lru()` gør det muligt for overordnede komponenter (f.eks. PostgreSQLs cache for prækompilerede sætninger) at slå lukkede sætningsmeddelelser sammen med udfasningen i én og samme netværksrunde.
- Understøtter dynamisk justering af kapaciteten under kørsel (`resize`) samt en nulkapacitetstilstand, hvor cachen deaktiveres.

## Grænsefladebeskrivelse

### Konstruktion og kapacitetsforespørgsler

- `Lru(capacity)`: Opretter en cache baseret på det maksimale antal poster. En kapacitet, der ikke er positiv, deaktiverer automatisk cachens funktion.
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: Forespørg kapacitet eller reducer den dynamisk. Ved overskridelse af grænsen returneres en liste over de udfasede poster i LRU-rækkefølge.

### Læsning, skrivning og udfasning

- `get(key)` / `peek(key)` / `contains(key)`: Søg efter en post. Kun `get` opdaterer rækkefølgen efter senest brug.
- `peek_mru()` / `peek_lru()`: Se den første og sidste post uden at ændre rækkefølgen.
- `iter()`: Gennemløb nøgle-værdi-par i rækkefølge fra senest brugte til længst ubrugte.
- `put(key, val)` / `get_or_insert(key, init)`: Skriv data ind eller udfør forsinket initialisering. Når cachen er fuld, returneres det gamle nøgle-værdi-par, der blev udfaset.
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: Præcis udfasning, sletning af en enkelt post eller nulstilling af den interne lagring.

Se kilden og testene i [lru](https://atomgit.com/anydb/api/tree/main/lru).
