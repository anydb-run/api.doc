# lb

Leabharlann do chothromaíocht lucht agus algartaim cúlbheartais easpónantúil, curtha i gcrích go hiomlán in MoonBit, gan spleáchais sheachtracha, agus ag tacú le targaí Native, Wasm-GC, Wasm agus JS.

Scoráitear amach algartaim rothlach meáraithe réidh, scamháil randamach cothrom agus meáraithe, agus cúlbheartas easpónantúil gearrtha le hoscailt; ní bhaineann sé le clog an chórais ná le foinse randamach, rud a fhágann gur furasta tástálacha aonair chinntitheacha agus athúsáid tras-ardáin.

## Sampla úsáide

I `moon.pkg`, cuir isteach:

```moonbit
import {
  "anydb/api/lb",
}
```

Cumraigh an cúlbheartas easpónantúil agus an t-eagróir rothlach meáraithe réidh:

```moonbit
// Ríomh moill athcheangail don uimhir attempt, le teorainn uasta agus straitéis oscailte curtha i bhfeidhm
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Cruthaigh eagróir rothlach meáraithe réidh de réir meáchain
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Ríomh in-situ ord failover do bhlaosc na nódanna iarrtacha
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algartaim agus gnéithe

- Nuair a bhíonn meáchain gach nód cothrom, tacaíonn `Swrr` an bhealach tapa rothlach le comharthaí ar am tairiseach; nuair nach bhfuil na meáchain cothrom, coinníonn sé dáileadh réidh chun tobanna as a chéile ó nóid arda meáchain a sheachaint
- Ceadaíonn `Swrr::order_subset`, `uniform_shuffle` agus `weighted_shuffle` go léir athshocrú in-situ bunaithe ar raonta innéacsanna, gan aon leithdháileadh breise bláisc
- Úsáideann `Backoff::delay_ms` obráluithe bit chun an teorainn uasta a ghearradh agus aritmetaic `Int64` chun rósháinn shuímh a chosc; tá sé ag tacú le hoscailt `None`, `Full` agus `Equal`

## Míniú ar na comhéadain

### Cúlbheartas easpónantúil gearrtha

- `Jitter`: eintéis mhód oscailte (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: cruthaigh cumraíocht agus ríomh moill na cúlbheartais i mílteagair

### Rothlach meáraithe réidh agus scamháil

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: cruthaigh agus athshocraigh staid an eagróra
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: roghnaigh an chéad nód eile nó socraigh ord tosaíochta do bhlaosc iarrthach
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: scamháil chothrom gan athchur agus scamháil meáraithe

### Cineálacha earráide

- `LbError`: cuimsíonn `InvalidBackoff` agus `InvalidWeights`, agus soláthraíonn sé modh `message()`

Feictear an cód foinse agus na tástálacha in [lb](https://github.com/anydb-run/api/tree/main/lb).
