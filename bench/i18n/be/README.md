# bench

Агульная для падпакаэтаў дапаможная бібліятэка мікрабэнчмаркавання перфармансу, якая прапануе адаптыўны таймер медыаны, дэтэрміністычны канструктар тэставых дадзеных і інструмент фарматавання метрык JSON, з падтрымкай мэт Native, Wasm, Wasm-GC і JS.

## Прыклад выкарыстання

Імпартаванне ў `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Выкарыстанне адаптыўнага таймера медыаны для вымярэння трываласці сінхронных і асінхронных ядраў, з вывадам аб'яднаных структураваных метрык:

```moonbit
// Падрыхтоўка дэтэрміністычных увадных сэрэяў і выкананне адаптыўнага мікрабэнчмаркавання
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Вывад метрык JSON у фармаце прайпускной здольнасці па байтах
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Апісанне інтэрфейсу

### Адаптыўнае вымярэнне медыаны

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: каліброўка колькасці ітэрацый праз адзіночны разгравальны праход або часовы бюджэт, вяртае `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: вымярэнне медыйнага часу ў мікрасекундах на кожны раўнд для асінхронных нагрузак

### Дэтэрміністычныя дадзеныя і метрыкі JSON

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: генерацыя псеўдавыпадковых байтавых пасядцоў, аднаўляльных паміж бэнчмаркамі
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: стварэнне стандартных JSON-аб'ектаў вынікаў бэнчмаркавання

Крынічны код і тэсты: [bench](https://atomgit.com/anydb/api/tree/main/bench).
