# lru

Eit høgtytande generisk LRU-cachelagringsbibliotek implementert heilt i MoonBit, med støtte for både Native- og Wasm-GC-mål.

Det nyttar ein statisk indeksarray kombinert med indeksar for ei dobbeltknytt liste og ei liste over attvunne ledige plassar. Etter oppvarming skjer lesing, skriving og utskifting på amortisert konstant tid, utan hyppig allokering av nodeobjekt. Når oppføringar blir skifta ut, sletta eller kapasiteten blir redusert, blir nøkkel- og verdireferansane automatisk tømde slik at GC kan frigjere dei i tide.

## Bruksdøme

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/lru",
}
```

Opprett ein cache med fast kapasitet, oppgrader treff ved oppslag og reserver utskiftingsplassar eksplisitt:

```moonbit
// Opprett ein cache med ei øvre kapasitetsgrense og skriv inn nøkkel-verdi-par
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Eit treff ved lesing flyttar oppføringa til enden for nyleg brukt, medan `peek` held den opphavlege rekkjefølgja
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Før eit nytt element blir skrive inn, kan ein skifte ut den lengst ubrukte oppføringa på førehand for å slå saman kostnadene ved ekstern opprydding
let pre_evict = cache.evict_if_full()
```

## Design og ytelse

- På lågt nivå blir den dobbeltknytte lista halden ved lag med heiltalsindeksar i staden for heap-peikarar, noko som reduserer belastninga på GC-skanninga og forbetrar cachelokaliteten
- Lista over ledige plassar saman med indeksen `Map[K, Int]` gjer at `get`, `put` og `remove` alle har konstant tidskompleksitet
- Tilbyr `evict_if_full()` og `pop_lru()`, slik at overliggjande lag (til dømes cachen for førehandskompilerte PostgreSQL-setningar) kan slå saman meldinga om å lukke setninga med utskiftinga i same nettverksrunde
- Støttar dynamisk justering av kapasiteten under køyring (`resize`) og ein modus der cachen blir deaktivert ved null kapasitet

## Grensesnittsdokumentasjon

### Konstruksjon og kapasitetsspørjingar

- `Lru(capacity)`: Konstruerer ein cache ut frå det maksimale talet på oppføringar; ein ikkje-positiv kapasitet slår automatisk av cacheåtferda
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: Spør etter eller reduserer kapasiteten dynamisk; når grensa blir overskriden, blir ei liste over utskifta oppføringar returnert i LRU-rekkjefølgje

### Lesing, skriving og utskifting

- `get(key)` / `peek(key)` / `contains(key)`: Slå opp oppføringar; berre `get` oppdaterer rekkjefølgja for nyleg brukt
- `peek_mru()` / `peek_lru()`: Sjå på oppføringa fremst og bakerst utan å endre rekkjefølgja
- `iter()`: Går gjennom nøkkel-verdi-par i rekkjefølgje frå nyleg brukt til lengst ubrukt
- `put(key, val)` / `get_or_insert(key, init)`: Skriv inn eller initierer forsinka; når kapasiteten er full, blir det gamle nøkkel-verdi-paret som blir skifta ut, returnert
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: Skift ut målretta, slett ei enkelt oppføring eller nullstill det interne lageret

Kjeldekoden og testane finn du i [lru](https://atomgit.com/anydb/api/tree/main/lru).
