# bench

Pomocná knihovna pro výkonové mikrobenchmarky sdílená mezi subbalíčky, poskytující adaptivní mediánový časovač, deterministický generátor testovacích dat a formátovač metrik JSON, se podporou cílů Native, Wasm, Wasm-GC a JS.

## Příklady použití

Vložte do `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Pomocí adaptivního mediánového časovače změřte dobu trvání synchronních i asynchronních jádrových operací a exportujte jednotné strukturované metriky:

```moonbit
// Připravte deterministický vstupní slice a proveďte adaptivní mikrobenchmarkové měření
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Exportujte metriky JSON ve formátu průtoku po bytech
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Popis rozhraní

### Adaptivní mediánové časování

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: pomocí jednorázového zahřátí nebo časového rozpočtu kalibruje počet iterací a vrací `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: měří mediánovou dobu trvání každého kola asynchronní zátěže v mikrosekundách

### Deterministická data a metriky JSON

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: generuje reprodukovatelné posloupnosti pseudonáhodných bajtů napříč benchmarky
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: vytváří standardní JSON objekty výsledků benchmarků

Zdrojový kód a testy najdete v [bench](https://atomgit.com/anydb/api/tree/main/bench).
