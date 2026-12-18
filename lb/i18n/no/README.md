# lb

Et lastbalanserings- og eksponentielt tilbakekallingsalgoritmebibliotek implementert utelukkende i MoonBit, uten eksterne avhengigheter, som støtter Native, Wasm-GC, Wasm og JS som målplattformer.

Isolerer jevnt vektet rundløping, tilfeldig omstilling med lik sannsynlighet og vektet tilfeldig omstilling samt trunkert eksponentielt tilbakekalling med jitter, uten binding til systemklokken eller tilfeldighetskilde, for å lette deterministiske enhetstester og gjenbruk på tvers av plattformer.

## Bruksempel

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/lb",
}
```

Konfigurer eksponentielt tilbakekalling og en jevnt vektet rundløpsplanlegger:

```moonbit
// Beregn forsinkelsen ved gjenforbindelsesforsøk number attempt, begrenset av en øvre grense og med jitter-strategi anvendt
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Opprett en jevnt vektet rundløpsplanlegger basert på vekter
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Beregn feilover-rekkefølgen for et utvalg kandidaternoder in-place
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algoritmer og funksjoner

- Når alle noders vekter er like, bruker `Swrr` hurtigstien med rundløping med konstant tid; ved ulike vekter opprettholdes en jevn fordeling for å unngå sammenhengende belastningstopper på noder med høy vekt
- `Swrr::order_subset`, `uniform_shuffle` og `weighted_shuffle` støtter alle in-place-omordning basert på indeksintervaller, uten ekstra allokering av skiver
- `Backoff::delay_ms` bruker bitvise operasjoner for å trunkere den øvre grensen samt `Int64`-aritmetikk for å forhindre flyteoverflyt, og støtter `None`, `Full` og `Equal`-jitter

## Grensesnittsdokumentasjon

### Trunkert eksponentielt tilbakekalling

- `Jitter`: Enum for jitter-moduser (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: Konstruer en konfigurasjon og beregn tilbakekallingstiden i millisekunder

### Jevnt vektet rundløping og omstilling

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: Konstruer og nullstill planleggerens tilstand
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: Velg neste node eller fastsett prioritetsrekkefølgen for et utvalg kandidater
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: Tilfeldig omstilling uten tilbakelegging, med henholdsvis lik vekt og vektet omstilling

### Feiltyper

- `LbError`: Omfatter `InvalidBackoff` og `InvalidWeights` og tilbyr metoden `message()`

Se [lb](https://github.com/anydb-run/api/tree/main/lb) for kildekode og tester.
