# lb

អ្នកវិទ្យុ algorithm ប្រភេទ load balancing និង exponential backoff ដែលអនុវត្តដោយ MoonBit សុទ្ធ គ្មាន external dependency ហើយគាំទ្រ target Native, Wasm-GC, Wasm និង JS។

រាប់បញ្ចូល algorithm smooth weighted round-robin, uniform ក៏ដូចជា weighted shuffle, ព្រមទាំង truncated exponential backoff ដែលមាន jitter; មិន bind ទៅនឹង system clock ឬ random source ជាក់លាក់ ដើម្បីងាយស្រួលធ្វើ deterministic unit test និង cross-platform reuse។

## ឧទាហរណ៍ប្រើប្រាស់

បញ្ចូលក្នុង `moon.pkg`៖

```moonbit
import {
  "anydb/api/lb",
}
```

Configure exponential backoff និង smooth weighted round-robin scheduler៖

```moonbit
// គណនា delay សម្រាប់ reconnect លើកទី attempt ដោយ cap តាម upper bound និងអនុវត្ត jitter strategy
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// បង្កើត smooth weighted round-robin scheduler តាម weight
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// គណនាលំដាប់ failover សម្រាប់ slice នៃ candidate node in-place
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algorithm និងលក្ខណៈ

- `Swrr` នៅពេល weight នៃ node ទាំងអស់ស្មើគ្នា នឹងប្រើ fast path របស់ cursor round-robin ក្នុង constant time; នៅពេល weight មិនស្មើគ្នា នឹងរក្សា smooth distribution ដើម្បីជៀសវាង high-weight node បង្កើត burst ជាប់គ្នា
- `Swrr::order_subset`, `uniform_shuffle` និង `weighted_shuffle` ទាំងមិនសុទ្ធតែគាំទ្រ in-place reorder ដោយផ្អែកលើ index range ដោយគ្មាន slice allocation បន្ថែម
- `Backoff::delay_ms` ប្រើ bit operation ដើម្បី cap upper bound និង `Int64` arithmetic ដើម្បីទប់ shift overflow; គាំទ្រ jitter ប្រភេទ `None`, `Full` និង `Equal`

## ពិពណ៌នា Interface

### ការកាត់ Exponential Backoff

- `Jitter`៖ enum របៀប jitter (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`៖ បង្កើត configuration និងគណនា backoff delay ជា millisecond

### Smooth Weighted Round-Robin និង Shuffle

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`៖ បង្កើត និង reset ស្ថានភាព scheduling
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`៖ ជ្រើស node បន្ទាប់ ឬកំណត់លំដាប់ priority សម្រាប់ slice candidate
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`៖ shuffle ដោយមិនដាក់ត្រឡប់ ទាំង uniform និង weighted

### ប្រភេទ Error

- `LbError`៖ រួមមាន `InvalidBackoff` និង `InvalidWeights` ដោយមាន method `message()`

Source code និង test ស្ថិតនៅ [lb](https://github.com/anydb-run/api/tree/main/lb)។
