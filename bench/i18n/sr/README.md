# bench

Заједничка библиотека за помоћ у перформансним микро-бенчмарк тестовима преко подпакета; обезбеђује адаптивни медијански тајмер, детерминистичке градиоце тест-података и алатке за форматирање JSON метрика, уз подршку за Native, Wasm, Wasm-GC и JS циљеве.

## Пример коришћења

Унесите у `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Користите адаптивни медијански тајмер за мерење времена синхроних и асинхроних језгара и излаз са унификованим структураним метрикама:

```moonbit
// Припремите детерминистички улазни сеч и извршите адаптивно микро-бенчмарк мерење времена
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Испишите JSON метрике у формату пропусности бајта
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Објашњење интерфејса

### Адаптивно мерење медијане времена

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: калибрација броја итерација једним загревањем или буџетом времена, повратак `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: мерење медијанског времена у микросекундама по кругу за асинхрона оптерећења

### Детерминистички подаци и JSON метрике

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: генерише псеудонаумилне бајтовске секвенце репродуцибилне преко бенчмаркова
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: конструише стандардне JSON објекте резултата бенчмаркова

Изворни код и тестови: [bench](https://atomgit.com/anydb/api/tree/main/bench).
