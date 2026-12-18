# bench

Споделена меѓу подпакувања помошна библиотека за перформансни микро-бенчмарк, која пружа адаптивен медијански тајмер, детерминистички генератор за тестови податоци и JSON форматер за метрики, со поддршка за Native, Wasm, Wasm-GC и JS цели.

## Примери за употреба

Внесувајте во `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Користете адаптивен медијански тајмер за мерење на синхроните и асинхроните јадрени трошоци и објавување на унифицирани структурирани метрики:

```moonbit
// Приготови детерминистички влезен срез и изврши адаптивно микро-бенчмарк мерење
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Прикажи JSON метрики во формат на бајтен промет
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Објаснување на интерфејсот

### Адаптивно медијанско мерење

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: Калибира бројот на итерации преку едно загревање или временски буџет и враќа `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: Мери медијанско микросекундно време по рунда за асинхрони работни оптоварувања

### Детерминистички податоци и JSON метрики

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: Генерира псеудослучни бајтни секвенци репродуцибилни низ бенчмарк тестови
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: Конструира стандардни JSON објекти за резултати од бенчмарк

Изворниот код и тестовите се наоѓаат во [bench](https://atomgit.com/anydb/api/tree/main/bench).
