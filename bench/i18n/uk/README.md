# bench

Бібліотека допоміжних засобів для мікроперформанс-тестування, спільно використовується між підпакетами; надає адаптивний таймер медіанного часу, засіб побудови детермінованих тестових даних та інструмент форматування метрик у JSON, підтримує цілі Native, Wasm, Wasm-GC та JS.

## Приклад використання

Імпортуйте у `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Виміряйте час виконання синхронних і асинхронних ядер за допомогою адаптивного таймера медіанного часу та виведіть уніфіковані структуровані метрики:

```moonbit
// Підготуйте детермінований вхідний слайс і виконайте адаптивне мікроперформанс-вимірювання
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Виведіть метрики JSON у форматі пропускної здатності за байтами
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Опис інтерфейсів

### Адаптивне вимірювання медіанного часу

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: калібрує кількість ітерацій за допомогою одного попереднього прогону або часового бюджету та повертає `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: вимірює медіанний час у мікросекундах для кожного раунду асинхронного навантаження

### Детерміновані дані та метрики JSON

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: генерує псевдовипадкові послідовності байтів, відтворювані між мікроперформанс-тестами
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: створює стандартні об'єкти JSON із результатами мікроперформанс-тестів

Джерельний код і тести див. у [bench](https://atomgit.com/anydb/api/tree/main/bench).
