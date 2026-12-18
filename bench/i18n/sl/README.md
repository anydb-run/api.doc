# bench

Deljena pomožna knjižnica za mikrobenchmark performans med podpakami, ki ponuja prilagodljiv medianski časovomer, deterministični graditelj podatkov za testiranje in orodje za oblikovanje JSON metrik; podpira cilje Native, Wasm, Wasm-GC in JS.

## Primer uporabe

Uvoz v `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Uporaba prilagodljivega medianskega časovomeru za merjenje trajanja sinhronih in asinhronih jedr ter izpis enotnih strukturiranih metrik:

```moonbit
// Pripravi deterministični vhodni razrez in izvedi prilagodljivo mikrobenchmarkiranje
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Izpiši JSON metrike v obliki bajtnega pretoka
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Opis vmesnika

### Prilagodljivo mediansko časovanje

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: kalibrira število iteracij z enkratno ogrevanjem ali časovnim proračunom in vrne `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: meri mediansko mikrosekundno trajanje na krog asinhronega dela

### Deterministični podatki in JSON metrike

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: generira pseudonaključno bajtno zaporedje, reproducibilno med benchmarki
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: konstruirajo standardne JSON objekte benchmark rezultatov

Virni koda in testi so na voljo na [bench](https://atomgit.com/anydb/api/tree/main/bench).
