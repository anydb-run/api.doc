# lb

Leabharlann algairim cothromachaidh luchdan is ais-tharraing easponantail, air a cur an gnìomh gu tur ann am MoonBit, gun eisimeileachdan a-muigh, a' toirt taic aig an aon àm do chinn-uidhe Native, Wasm-GC, Wasm is JS.

Tha algairim cothromachaidh cuibheasach le cuideam, measgachadh suaimhneach co-ionann is le cuideam, is ais-tharraing easponantail ghearrte le crith air an toirt a-mach, gun a bhith ceangailte ri clog an t-siostaim no ri tùs air thuaiream, a' dèanamh furasta deuchainnean aonair shònraichte is ath-chleachdadh thar àrd-ùrlaran.

## Eisimpleir cleachdaidh

Cuir a-steach ann an `moon.pkg`:

```moonbit
import {
  "anydb/api/lb",
}
```

Cuir an ro-sheòladair air dòigh airson ais-tharraing easponantail is cothromachadh cuibheasach le cuideam:

```moonbit
// Àireamhachadh dàil an ath-cheangail aig an oidhirp attempt, le uachdar-sàbhailte agus ro-innleachd crith air a cur an sàs
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Cruthaich ro-sheòladair cothromachaidh cuibheasach le cuideam a rèir nan cuideaman
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Àireamhachadh an sàs òrdugh ghluasad-fàilligeadh airson sgoltadh nan nòdan tagraiche
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algairimean is feartan

- Nuair a tha cuideam gach nòd co-ionann, gabhaidh `Swrr` an slighe luath cothromachaidh clàr-amais le ùine chunbhalach; nuair nach eil na cuideaman co-ionann, cumaidh e sgaoileadh rèidh gus casg a chur air nòdan le cuideam àrd bho bhith a' faighinn bàistean leantainneach
- `Swrr::order_subset`, `uniform_shuffle` is `weighted_shuffle` uile a' toirt taic do ath-òrdachadh in-situ stèidhichte air raointean àireimhean, gun sònrachadh sgoltaidh a bharrachd
- `Backoff::delay_ms` cleachdas obrachaidhean bhìog gus an uachdar a ghearradh is àireamhachd `Int64` gus casg a chur air sàrachadh gluasaid; a' toirt taic do chrith `None`, `Full` is `Equal`

## Mìneachadh nan eadar-aghaidhean

### Ais-tharraing easponantail ghearrte

- `Jitter`: eumaraitear mòdan crith (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: cruthaich rèiteachadh is àireamhach nan miliseunadan ais-tharraing

### Cothromachadh cuibheasach le cuideam is measgachadh

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: cruthaich is ath-shuidhich staid an ro-sheòladaidh
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: tagh an ath nòd no stèidhich òrdugh phrìomhachais airson sgoltadh nan tagraichean
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: measgachadh gun ath-fhillteachd, co-ionann is le cuideam

### Seòrsaichean mearachd

- `LbError`: a' gabhail a-steach `InvalidBackoff` is `InvalidWeights`, a' solarachadh modh `message()`

Faicear an còd-tùs is na deuchainnean aig [lb](https://github.com/anydb-run/api/tree/main/lb).
