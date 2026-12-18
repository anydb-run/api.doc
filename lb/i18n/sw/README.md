# lb

Maktaba ya algoriti za usawazishaji wa mzigo na kurudi nyuma kwa kielelezo iliyotekelezwa kwa MoonBit safi, bila utegemezi wa nje, na inasaidia malengo ya Native, Wasm-GC, Wasm na JS kwa wakati mmoja.

Inatenganisha mzunguko laini wa uzani, kuchanganya kwa nasibu kwa uwezekano sawa na kwa uzani, na algoriti ya kurudi nyuma kwa kielelezo iliyokatwa yenye jitter; haifungamani na saa ya mfumo au chanzo cha nasibu, hivyo kuwezesha upimaji wa kitengo wa uhakika na utumiaji tena katika majukwaa mbalimbali.

## Mifano ya matumizi

Ingiza katika `moon.pkg`:

```moonbit
import {
  "anydb/api/lb",
}
```

Sanidi kipanga ratiba cha kurudi nyuma kwa kielelezo na mzunguko laini wa uzani:

```moonbit
// Hesabu ucheleweshaji wa kuunganisha tena wa jaribio la attempt, ukiwa umefungwa na kikomo cha juu na kutumia mkakati wa jitter
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Unda kipanga ratiba cha mzunguko laini wa uzani kulingana na uzani
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Kokoa mpangilio wa kuhama kwa hitilafu wa kipande cha nodi zinazowezekana mahali papo hapo
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algoriti na vipengele

- `Swrr` inatumia njia ya haraka ya mzunguko wa kielekezi ya muda wa kudumu wakati uzani wa nodi zote ni sawa; wakati uzani si sawa, hudumisha usambazaji laini, ikiepuka mlipuko wa mfululizo wa nodi zenye uzani wa juu
- `Swrr::order_subset`, `uniform_shuffle` na `weighted_shuffle` zote zinaunga mkono kupanga upya mahali papo hapo kulingana na masafa ya faharisi, bila ugawaji wa ziada wa kipande
- `Backoff::delay_ms` hutumia shughuli za biti kukatiza kikomo cha juu na hesabu za `Int64` kuzuia kufurika kwa uhamishaji wa biti, na kusaidia mtetemo wa `None`, `Full` na `Equal`

## Maelezo ya Kiolesura

### Kurudi nyuma kwa kiwango cha kielelezo kilichokatizwa

- `Jitter`: orodha ya aina za mtetemo (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: tengeneza usanidi na uhesabu idadi ya milisekunde za kurudi nyuma

### Mzunguko wa uzani laini na kuchanganya

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: kutengeneza na kuweka upya hali ya upangaji
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: chagua nodi inayofuata au panga mfuatano wa kipaumbele kwa kipande cha wagombea
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: kuchanganya bila kurudisha kwa uzani sawa na kwa uzani

### Aina za makosa

- `LbError`: ina `InvalidBackoff` na `InvalidWeights`, hutoa mbinu ya `message()`

Msimbo wa chanzo na majaribio yapo kwenye [lb](https://github.com/anydb-run/api/tree/main/lb)。
