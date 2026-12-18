# bench

Субпакетлар арасында уртак кулланыла торган җитештерүчәнлек микро-бенчмаркы ярдәмче китапханәсе; ул адаптив медиан таймерын, детерминистик сынау мәгълүматлары төзүчесен һәм JSON күрсәткечләрен форматлау коралын тәкъдим итә, шулай ук Native, Wasm, Wasm-GC һәм JS максат платформаларын хуплый.

## Куллану мисалы

`moon.pkg` файлына кертегез:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Адаптив медиан таймеры ярдәмендә синхрон һәм асинхрон ядро операцияләренең вакыт чыгымнарын үлчәп, бердәм структуризацияләнгән күрсәткечләрне чыгарыгыз:

```moonbit
// Детерминистик кереш слайсын әзерләп, адаптив микро-бенчмарк таймерын эшләтегез
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Байт буенча үткәрүчәнлек форматында JSON күрсәткечләрен чыгарыгыз
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Интерфейс аңлатмасы

### Адаптив медиан таймингы

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: бер тапкыр җылыту яки вакыт бюджеты ярдәмендә итерацияләр санын көйләп, `(median_us, xor_sink)` кыйммәтен кайтара
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: асинхрон эш йөкләмәсенең һәр раундындагы медиан микросекунд вакытын үлчи

### Детерминистик мәгълүматлар һәм JSON күрсәткечләре

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: микро-бенчмарклар аша кабатланучы псевдочырак байтлар эзлеклелеген тудыра
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: стандарт бенчмарк нәтиҗәләре өчен JSON объекты төзи

Чыганак коды һәм сынаулар [bench](https://atomgit.com/anydb/api/tree/main/bench) бүлегендә.
