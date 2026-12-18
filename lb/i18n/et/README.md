# lb

Puhtalt MoonBitis rakendatud koormuse jaotuse ja eksponentsiaalse tagasitõmbumise algoritmide teek, ilma väliseid sõltuvusi, toetab samal ajal Native, Wasm-GC, Wasm ja JS sihtmärke.

Eraldatud on sujuv kaalutud ringhääletus, võrdse tõenäosusega ja kaalutud juhuslik sorteerimine ning võnkega katkestatud eksponentsiaalne tagasitõmbumine. Algoritmid ei ole seotud süsteemikellaga ega juhuslikkuseallikaga, mis hõlbustab deterministlikke üksusteste ja platvormidevahelist taaskasutust.

## Kasutusnäide

Lisa `moon.pkg`-i:

```moonbit
import {
  "anydb/api/lb",
}
```

Konfigureeri eksponentsiaalse tagasitõmbumise ja sujuva kaalutud ringhääletuse plaanija:

```moonbit
// Arvuta attempt-ndi ühenduse taastamise viivitus, piirates ülempiiriga ja rakendades võnkestrateegiat
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Loo kaalude põhjal sujuv kaalutud ringhääletuse plaanija
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Arvuta kohapeal kandidaatsõlmede lõigu tõrkeülekande järjekord
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algoritmid ja omadused

- Kui kõigi sõlmede kaalud on võrdsed, kasutab `Swrr` konstantse ajaga kursoripõhist ringhääletuse kiirteed; ebaühtlaste kaalude korral säilitab see sujuva jaotuse, vältides suurte kaaludega sõlmede järjestikuseid koormuspilke
- `Swrr::order_subset`, `uniform_shuffle` ja `weighted_shuffle` toetavad kõik kohapealset ümberkorraldamist alusindeksite vahemiku põhjal, ilma täiendavaid lõike eraldamata
- `Backoff::delay_ms` kasutab bittarvutusi ülempiiri katkestamiseks ja `Int64`-aritmeetikat nihutamisülevoolu vältimiseks ning toetab `None`, `Full` ja `Equal` võnke

## Liidesed

### Katkestatud eksponentsiaalne tagasitõmbumine

- `Jitter`: võnke režiimide loend (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: loob konfiguratsiooni ja arvutab tagasitõmbumise millisekundid

### Sujuv kaalutud ringhääletus ja sorteerimine

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: loob ja lähtestab plaanija oleku
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: valib järgmise sõlme või määrab kandidaatlõigule prioriteedijärjekorra
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: tagastamata võrdse kaaluga ja kaalutud sorteerimine

### Veatüübid

- `LbError`: sisaldab `InvalidBackoff` ja `InvalidWeights`, pakub meetodit `message()`

Lähtekood ja testid leiate aadressilt [lb](https://github.com/anydb-run/api/tree/main/lb).
