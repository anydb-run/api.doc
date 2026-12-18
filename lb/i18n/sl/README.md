# lb

Knjižnica za algoritme uravnoteženja obremenitve in eksponentnega umika, povsem implementirana v MoonBitu, brez zunanjih odvisnosti, podpira tarče Native, Wasm-GC, Wasm in JS.

Izločeni so algoritmi gladkega ponderiranega krožnega izbiranja, enakomernega verjetnostnega in ponderiranega naključnega mešanja ter obrezanega eksponentnega umika z nihanjem. Niso vezani na sistemsko uro ali vir naključnosti, kar omogoča deterministične posamične teste in ponovno uporabo med platformami.

## Primer uporabe

Uvozite v `moon.pkg`:

```moonbit
import {
  "anydb/api/lb",
}
```

Konfigurirajte eksponentni umik in načrtovalnik gladkega ponderiranega krožnega izbiranja:

```moonbit
// Izračuna zakasnitev pri poskusu ponovne povezave attempt, omejeno z zgornjo mejo in z uporabo strategije nihanja
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Ustvari načrtovalnik gladkega ponderiranega krožnega izbiranja glede na uteži
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Na mestu izračuna zaporedje preusmeritve v primeru okvare za rezino izbirnih vozlišč
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algoritmi in značilnosti

- `Swrr` pri enakih utežih vseh vozlišč uporabi hitro pot s stalnim časom in kazalnikom; pri neenakih utežih ohranja gladko porazdelitev ter prepreči zaporedne sunkovite zahtevke na vozliščih z visoko utežjo
- `Swrr::order_subset`, `uniform_shuffle` in `weighted_shuffle` podpirajo preurejanje na mestu glede na interval indeksov, brez dodatne alokacije rezin
- `Backoff::delay_ms` z bitnimi operacijami obreže zgornjo mejo in z aritmetiko `Int64` prepreči preliv pri premiku bitov; podpira nihanje `None`, `Full` in `Equal`

## Opis vmesnikov

### Obrezani eksponentni umik

- `Jitter`: enumeracija načinov nihanja (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: ustvari konfiguracijo in izračuna zakasnitev v milisekundah

### Gladko ponderirano krožno izbiranje in mešanje

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: ustvari in ponastavi stanje načrtovalnika
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: izbere naslednje vozlišče ali določi zaporedje prednosti za rezino izbirnih vozlišč
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: mešanje brez vračanja z enakimi oziroma s ponderiranimi utežmi

### Vrste napak

- `LbError`: vključuje `InvalidBackoff` in `InvalidWeights` ter zagotavlja metodo `message()`

Izvirno kodo in teste najdete v [lb](https://github.com/anydb-run/api/tree/main/lb).
