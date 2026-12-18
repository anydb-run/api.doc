# lb

Eit bibliotek for lastbalansering og eksponentiell backoff, implementert berre i MoonBit, heilt utan eksterne avhengnader og med støtte for måla Native, Wasm-GC, Wasm og JS.

Algoritmane for jamnt vekta rundkøyring, tilfeldig omblanding med like sannsyn og med vekting, og avkorta eksponentiell backoff med jitter er skilde ut. Dei er ikkje bundne til systemklokka eller noka tilfeldigheitskjelde, noko som gjer deterministiske einingstestar og gjenbruk på tvers av plattformar enkelt.

## Bruksdøme

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/lb",
}
```

Set opp eksponentiell backoff og ein planleggjar for jamnt vekta rundkøyring:

```moonbit
// Rekn ut forseinkinga for gjenkoplingsforsøk nummer attempt, med øvre grense og jitter-strategi
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Opprett ein planleggjar for jamnt vekta rundkøyring ut frå vektene
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Rekn ut failover-rekkjefølgja for snittet med kandidatnodar i same snitt
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algoritmar og eigenskapar

- Når alle nodane har same vekt, brukar `Swrr` ein raskveg for markørbasert rundkøyring med konstant tid; ved ulike vekter held han ei jamn fordeling og unngår at nodar med høg vekt blir valde i lange, samanhengande seriar
- `Swrr::order_subset`, `uniform_shuffle` og `weighted_shuffle` støttar alle omordning i same snitt innanfor eit indeksintervall, utan ekstra tildelingar av snitt
- `Backoff::delay_ms` brukar bitoperasjonar til å avgrense maksimumsverdien og `Int64`-aritmetikk for å hindre overflyt ved bitskift, og støttar `None`-, `Full`- og `Equal`-jitter

## Grensesnittskildring

### Avkorta eksponentiell backoff

- `Jitter`: opplistingstype for jittermodus (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: opprettar ei konfigurasjon og reknar ut backoff-forseinkinga i millisekund

### Jamnt vekta rundkøyring og omblanding

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: oppretting og nullstilling av planleggingstilstanden
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: vel neste node eller fastset prioritetsrekkjefølgja for kandidatsnittet
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: omblanding utan tilbakelegging, med høvesvis like sannsyn og vekting

### Feiltypar

- `LbError`: omfattar `InvalidBackoff` og `InvalidWeights`, og har metoden `message()`

Sjå [lb](https://github.com/anydb-run/api/tree/main/lb) for kjeldekode og testar.
