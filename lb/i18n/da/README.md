# lb

Et algoritmebibliotek til belastningsbalancering og eksponentiel backoff, implementeret udelukkende i MoonBit, uden eksterne afhængigheder og med understøttelse af Native, Wasm-GC, Wasm og JS som målplatforme.

Udskiller algoritmerne for jævn vægtet round-robin, tilfældig omrokering med lige sandsynlighed og vægtet omrokering samt trunkeret eksponentiel backoff med jitter uden bindinger til systemuret eller en tilfældighedskilde, hvilket letter deterministiske enhedstests og genbrug på tværs af platforme.

## Brugseksempel

Importér i `moon.pkg`:

```moonbit
import {
  "anydb/api/lb",
}
```

Konfigurér eksponentiel backoff og en planlægger til jævn vægtet round-robin:

```moonbit
// Beregn forsinkelsen for genopkoblingsforsøg nr. attempt, begræns den til den øvre grænse, og anvend jitter-strategien
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Opret en planlægger til jævn vægtet round-robin ud fra vægtene
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Beregn in-place failover-rækkefølgen for udsnittet af kandidatnoder
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algoritmer og funktioner

- `Swrr` bruger en hurtig markørbaseret round-robin-sti i konstant tid, når alle noder har samme vægt; ved forskellige vægte opretholdes en jævn fordeling, så noder med høj vægt ikke vælges i lange, uafbrudte serier
- `Swrr::order_subset`, `uniform_shuffle` og `weighted_shuffle` understøtter alle in-place omarrangering baseret på indeksintervaller uden ekstra slice-allokeringer
- `Backoff::delay_ms` bruger bitoperationer til trunkering af den øvre grænse samt `Int64`-aritmetik for at forhindre overløb ved bitforskydninger og understøtter jittertilstandene `None`, `Full` og `Equal`

## Grænsefladebeskrivelse

### Trunkeret eksponentiel backoff

- `Jitter`: optællingstype for jittertilstande (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: Opretter konfigurationen og beregner backoff-forsinkelsen i millisekunder

### Jævn vægtet round-robin og omrokering

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: Opretter og nulstiller planlæggerens tilstand
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: Vælger næste node eller fastlægger prioritetsrækkefølgen for kandidatudsnittet
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: Ligevægtet og vægtet omrokering uden tilbagelægning

### Fejltyper

- `LbError`: Indeholder `InvalidBackoff` og `InvalidWeights` og stiller metoden `message()` til rådighed

Kildekode og tests findes i [lb](https://github.com/anydb-run/api/tree/main/lb).
