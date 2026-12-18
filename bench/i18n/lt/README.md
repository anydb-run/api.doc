# bench

Tarp pakičių bendrinama našumo mikrobenchmarkų pagalbos biblioteka, teikianti adaptinį medianos laiko matuoklį, deterministinį testo duomenų generatorių ir JSON rodiklių formatavimo įrankius, palaikančią Native, Wasm, Wasm-GC ir JS tikslus.

## Naudoimo pavyzdys

Įtraukti į `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Naudoti adaptinį medianos laiko matuoklį sinchroninių ir asinchroninių branduolių užtrūkimo matavimui bei uniformuotų struktūruotų rodiklių išvedimui:

```moonbit
// Paruošti deterministinį įėjimo skynelį ir vykdyti adaptinį mikrobenchmarko laiko matavimą
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Išvesti JSON rodiklius, formatuotus pagal baitų pralaidumą
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Sąsajos aprašymas

### Adaptinis medianos laiko matavimas

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: per vienkartinius įkaitinimo ciklus arba laiko biudžetą kalibruoja iteracijų skaičių ir grąžina `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: matuoja asinchroninių apkrovų medianinį mikrosekundžių užtrūkimą per ratą

### Deterministiniai duomenys ir JSON rodikliai

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: generuoja tarp benchmarkų atkartojamą pseudoatsitiktinę baitų seką
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: suformuoja standartinį benchmarko rezultatų JSON objektą

Šaltinio kodas ir testai – žr. [bench](https://atomgit.com/anydb/api/tree/main/bench).
