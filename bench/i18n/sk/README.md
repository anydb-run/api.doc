# bench

Pomožná knižnica pre výkonostné mikrobenchmarky zdieľaná medzi subbalíkmi, poskytujúca adaptívny mediánový časovač, deterministický generátor testovacích údajov aj formátovač JSON metrík; podporuje ciele Native, Wasm, Wasm-GC a JS.

## Príklad použitia

Importujte do `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Pomocou adaptívneho mediánového časovača zmerajte trvanie synchronných aj asynchronných jadier a vygenerujte jednotné štruktúrované metriky:

```moonbit
// Pripravte deterministický vstupný snippet a spustite adaptívne mikrobenchmarkové meranie
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Výstup metrík v JSON formáte podľa priepustnosti v bajtoch
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Popis rozhrania

### Adaptívne meranie mediánu

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: kalibrácia počtu iterácií jedným zahrievacím cyklom alebo časovým rozpočtom, vráti `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: meranie mediánového trvania v mikrosekundách na kolo pre asynchronné pracovné záťaže

### Deterministické údaje a JSON metriky

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: generovanie reprodukovateľných pseudonáhodných sekvencií bajtov naprieč benchmarkmi
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: zostavenie štandardného JSON objektu s výsledkom benchmarku

Zdrojový kód a testy nájdete v [bench](https://atomgit.com/anydb/api/tree/main/bench).
