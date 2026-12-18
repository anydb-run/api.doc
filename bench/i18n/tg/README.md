# bench

Китоби ёрирасоии микро-бенчмарки иҷроиш, ки байни зерпакетҳо мубодила мешавад; таймери адаптивии медианӣ, сохтгари додаҳои санҷишии муайян ва абзори форматикунонии нишондиҳандаҳои JSON-ро пешниҳод мекунад ва ҳадафҳои Native, Wasm, Wasm-GC ва JS-ро дастгирӣ мекунад.

## Мисоли истифода

Дар `moon.pkg` ворид кунед:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Таймери адаптивии медианиро барои чен кардани вақти иҷрои ядрои синхронӣ ва асинхронӣ истифода барда, нишондиҳандаҳои якхелаи сохторёфта бароварда кунед:

```moonbit
// Тайёр кардани срези вуруди муайян ва иҷрои микро-бенчмарки адаптивии ченкунии вақт
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Баровардани нишондиҳандаҳои JSON дар формати сарпаи байтӣ
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Шарҳи интерфейсҳо

### Ченкунии вақт бо таймери адаптивии медианӣ

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: аз рӯи як давраи гармкунӣ ё буҷаи вақтӣ шумораи такрорҳоро мутобиқ карда, `(median_us, xor_sink)`-ро бармегардонад
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: вақти миёнаи микросониёи ҳар даври боркунии асинхрониро чен мекунад

### Додаҳои муайян ва нишондиҳандаҳои JSON

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: пайдарпаии тасодуфӣ-сохтаи байтҳоро тавлид мекунад, ки дар байни санҷишҳои меъёрӣ такроршаванда аст
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: объектҳои JSON-и меъёрӣ барои натиҷаҳои санҷиш месозанд

Манбаъ ва санҷишҳоро дар [bench](https://atomgit.com/anydb/api/tree/main/bench) бинед.
