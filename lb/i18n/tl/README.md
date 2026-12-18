# lb

Isang library ng load balancing at exponential backoff na buong ipinatupad sa MoonBit, walang external na dependency, at sumusuporta sa mga target na Native, Wasm-GC, Wasm, at JS.

Inihiwalay nito ang smooth weighted round-robin, equal-probability at weighted random shuffling, pati ang truncated exponential backoff na may jitter; hindi ito nakatali sa system clock o random source, kaya madaling gawing deterministic na unit test at gamitin sa iba't ibang platform.

## Halimbawa ng paggamit

I-import sa `moon.pkg`:

```moonbit
import {
  "anydb/api/lb",
}
```

I-configure ang exponential backoff at smooth weighted round-robin scheduler:

```moonbit
// Kalkulahin ang delay para sa ika-attempt na reconnection, na may upper limit at jitter strategy
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Gumawa ng smooth weighted round-robin scheduler batay sa weight
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Kalkulahin nang in-place ang failover order para sa slice ng mga candidate node
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Mga algorithm at feature

- Kapag magkakapantay ang weight ng lahat ng node, ginagamit ng `Swrr` ang fast path ng constant-time cursor round-robin; kapag hindi magkakapantay, pinapanatili nito ang smooth na distribusyon para maiwasan ang sunod-sunod na burst sa mga node na may mataas na weight
- Sinusuportahan ng `Swrr::order_subset`, `uniform_shuffle`, at `weighted_shuffle` ang in-place na muling pagsasaayos batay sa index range, nang walang karagdagang slice allocation
- Ginagamit ng `Backoff::delay_ms` ang bitwise operation para i-truncate ang upper limit at `Int64` arithmetic para maiwasan ang overflow sa shift; sinusuportahan nito ang jitter na `None`, `Full`, at `Equal`

## Paliwanag sa interface

### Truncated exponential backoff

- `Jitter`: enum para sa jitter mode (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: Gumawa ng configuration at kalkulahin ang backoff sa millisecond

### Smooth weighted round-robin at shuffling

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: Gumawa at i-reset ang estado ng scheduler
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: Pumili ng susunod na node o ayusin ang priority sequence para sa candidate slice
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: Without-replacement na equal-weight at weighted shuffling

### Mga uri ng error

- `LbError`: Naglalaman ng `InvalidBackoff` at `InvalidWeights`, at may `message()` method

Ang source code at mga test ay nasa [lb](https://github.com/anydb-run/api/tree/main/lb).
