# bench

Gemeinsam über Subpakete hinweg genutzte Hilfsbibliothek für Performance-Mikrobenchmarks. Stellt einen adaptiven Median-Timer, einen deterministischen Testdaten-Builder sowie ein JSON-Metriken-Formatierungstool bereit und unterstützt die Zielplattformen Native, Wasm, Wasm-GC und JS.

## Verwendungbeispiele

In `moon.pkg` importieren:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Messung der Ausführungszeit synchroner und asynchroner Kernels mit dem adaptiven Median-Timer sowie Ausgabe einheitlicher strukturierter Metriken:

```moonbit
// Deterministische Eingabe-Slices vorbereiten und adaptives Mikrobenchmark-Timing ausführen
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// JSON-Metriken im Bytes-Durchsatz-Format ausgeben
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## API-Referenz

### Adaptives Median-Timing

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: Kalibriert die Iterationsanzahl über ein einmaliges Warm-up oder ein Zeitbudget und gibt `(median_us, xor_sink)` zurück
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: Misst die Median-Ausführungszeit in Mikrosekunden pro Runde für asynchrone Workloads

### Deterministische Daten und JSON-Metriken

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: Erzeugt reproduzierbare pseudozufällige Bytesequenzen über Benchmarks hinweg
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: Erzeugt standardisierte JSON-Objekte für Benchmarkergebnisse

Quellcode und Tests unter [bench](https://atomgit.com/anydb/api/tree/main/bench).
