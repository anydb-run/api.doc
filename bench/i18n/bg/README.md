# bench

Споделена между подпакети помощна библиотека за микроперформансови бенчмарки, предлагаща адаптивен медианен таймер, детерминиран конструктор на тестови данни и инструмент за форматиране на JSON метрики, с поддръжка за цели Native, Wasm, Wasm-GC и JS.

## Пример за употреба

Включете в `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Използвайте адаптивния медианен таймер, за да измерите времето на синхронни и асинхронни ядрени операции и да изведете единни структурирани метрики:

```moonbit
// Подгответе детерминиран входен слайс и изпълнете адаптивно микробенчмарк измерване
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Изведете JSON метриките във формат на байтова пропускателна способност
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Описание на интерфейса

### Адаптивно медианно измерване

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: калибрира броя итерации чрез единично загряване или времева квота и връща `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: измерва медианното време в микросекунди за всеки цикъл на асинхронно натоварване

### Детерминирани данни и JSON метрики

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: генерира възпроизводим псевдослучаен байтов низ, репродуцируем между различни бенчмарк тестове
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: създава стандартен JSON обект с резултати от бенчмарк

Изходният код и тестовете са в [bench](https://atomgit.com/anydb/api/tree/main/bench).
