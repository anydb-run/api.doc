# lb

Bókasafn fyrir álagsjöfnun og veldisbakslag, útfært eingöngu í MoonBit, án allra ytri háða, sem styður jafnframt Native-, Wasm-GC-, Wasm- og JS-markvettvanga.

Aðgreinir slétta vægda loturöðun, jafnlíkinda- og vægda slembiröðun og afskorið veldisbakslag með skakki; er ekki bundið við kerfisklukku eða slembigjafa, sem auðveldar ákvarðanleg einingapróf og endurnýtingu milli vettvanga.

## Notkunardæmi

Bættu við í `moon.pkg`:

```moonbit
import {
  "anydb/api/lb",
}
```

Stilltu veldisbakslagið og skipuleggjandann fyrir slétta vægda loturöðun:

```moonbit
// Reiknaðu töf fyrir attempt. endurtengingartilraun, takmarkaðu hana við efri mörk og beittu skakkastefnu
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Búðu til skipuleggjanda fyrir slétta vægda loturöðun út frá vægum
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Reiknaðu á staðnum bilunaryfirfærsluröð fyrir snið kærunúta
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Reiknirit og eiginleikar

- `Swrr` fer hraðbraut með loturöðun bendis í föstum tíma þegar vægi allra hnúta eru jöfn; við ójöfn vægi heldur það sléttri dreifingu og kemur í veg fyrir að hnútar með miklu vægi fái samfelldar beiðnahrasir
- `Swrr::order_subset`, `uniform_shuffle` og `weighted_shuffle` styðja öll endurröðun á staðnum yfir vísatölubil, án allrar aukaúthlutunar á sniðum
- `Backoff::delay_ms` notar bitaaðgerðir til að stytta hámarkið og `Int64`-reikning til að koma í veg fyrir yfirflæði við bitahliðrun; styður `None`-, `Full`- og `Equal`-skak

## Lýsing á viðmóti

### Afskorið veldisbakslag

- `Jitter`: upptalning yfir skakstillingar (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: býr til stillingar og reiknar bakslagstöf í millisekúndum

### Slétt vægd loturöðun og slembiröðun

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: býr til og endurstillir ástand skipuleggjandans
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: velur næsta hnút eða ákvarðar forgangsröð fyrir kærunútasnið
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: jafnvægd og vægd slembiröðun án aftursetningar

### Villutegundir

- `LbError`: inniheldur `InvalidBackoff` og `InvalidWeights` og býður upp á `message()`-aðferð

Frumkóði og prófanir má finna í [lb](https://github.com/anydb-run/api/tree/main/lb).
