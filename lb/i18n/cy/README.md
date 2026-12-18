# lb

Llyfrgell algorithmau cloi llwyth a chilio esbonyddol wedi'i chyflwyno'n llwyr mewn MoonBit, heb ddibyniaethau allanol, sy'n cefnodi nodweddion Native, Wasm-GC, Wasm a JS ar yr un pryd.

Algorithmau cloi cylchredol pwysol llyfn, cymysgu ar hap â thebygolrwydd cyfartal, cymysgu ar hap pwysol a chilio esbonyddol torri â chwyldro, heb eu clymu i gloc system na ffynhonnell ar hap, gan hwyluso profion unigol pendant a hailddefnyddio ar draws platfformau.

## Enghraifft o ddefnydd

Ychwanegwch yn `moon.pkg`:

```moonbit
import {
  "anydb/api/lb",
}
```

Gosodwch y cilio esbonyddol a'r gweithredydd cloi cylchredol pwysol llyfn:

```moonbit
// Cyfrifo oedi ailgysylltu ar gyfer y triniaeth attempt, wedi'i gyfyngu gan y terfyn uchaf ac yn gweithredu strategaeth chwyldro
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Creu gweithredydd cloi cylchredol pwysol llyfn yn ôl pwysau
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Cyfrifo drefn clirio methiant y darn o nodau ymgeisiol yn lle
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algorithmau a nodweddion

- Pan fo pwysau pob nod yn gyfartal, mae `Swrr` yn defnyddio llwybr cyflym cloi cylchredol cofnod amser cyson; pan fo pwysau anghyffârn, mae'n cadw dosbarthiad llyfn i osgodi gwaith ar hap o nodau pwysau uchel yn olynol
- Mae `Swrr::order_subset`, `uniform_shuffle` a `weighted_shuffle` i gyd yn cefnogi ail-drefnu yn lle ar sail cyfnod mynegai, heb neilltuo darnau ychwanegol
- Mae `Backoff::delay_ms` yn defnyddio gweithrediadau bit i dorri'r terfyn uchaf ac yn defnyddio cyfrifiadur `Int64` i atal gorlif symud bit, gan gefnogi chwyldro `None`, `Full` a `Equal`

## Esboniad o'r rhyngwyneb

### Cilio esbonyddol torri

- `Jitter`: enwogrwydd moddau chwyldro (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: creu gosodiadau a chyfrif yr oedi mewn milysagiadau

### Cloi cylchredol pwysol llyfn a chymysgu

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`:
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: Dewis y nod nesaf neu drefnu dilyniant blaenoriaeth ar gyfer sleis yr ymgeiswyr
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: Sifflo pwysau cyfartal a sifflo pwysedig heb ailosod

### Mathau o wallau

- `LbError`: Yn cynnwys `InvalidBackoff` a `InvalidWeights`, gan ddarparu'r dull `message()`

Gweler y cod ffynhonnell a'r profion yn [lb](https://github.com/anydb-run/api/tree/main/lb).
