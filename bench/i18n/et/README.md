# bench

Jagatud jõudluse mikrobenchmarkimise abiteek, mis pakub adaptiivset mediaan-taimerit, deterministlikku testandmete ehitajat ja JSON mõõdikute vormindamistööriista ning toetab sihtmärke Native, Wasm, Wasm-GC ja JS.

## Kasutusnäide

Tooge sisse `moon.pkg`-is:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Kasutage adaptiivset mediaan-taimerit sünkroonsete ja asünkroonsete tuumade kestuse mõõtmiseks ning väljastage ühisteid struktureeritud mõõdikuid:

```moonbit
// Valmistage deterministlik sisendviil ja täitke adaptiivne mikrobenchmarki mõõtemine
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Väljastage JSON mõõdikud baitleku vormingus
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Liidese kirjeldus

### Adaptiivne mediaan-taime

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: kalibreerib iteratsioonide arvu ühe soojendusajaga või ajaeelarve alusel ning tagastab `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: mõõdab asünkroonse töökoormuse iga vooru mediaankestust mikrosekundites

### Deterministlikud andmed ja JSON mõõdikud

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: genereerib benchmarkide vahel reprodutseeritava pseudajuhusliku baitekahani
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: loob standardse benchmarkitulemuse JSON-objekti

Allikas ja testid: [bench](https://atomgit.com/anydb/api/tree/main/bench).
