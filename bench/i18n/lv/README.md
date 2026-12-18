# bench

Veiktspējas mikrobenchmarku palīgbibliotēka, kas koplietojama starpakām, piedāvā adaptīvu mediānas taimeru, determinētu testa datu konstructoru un JSON rādītāju formatēšanas rīku, atbalstot Native, Wasm, Wasm-GC un JS mērķus.

## Lietošanas piemērs

Importēt `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Izmantot adaptīvo mediānas taimeri, lai izmērītu sinhrono un asinhrono kodila darbības ilgumu, un izvadīt vienotus strukturētus rādītājus:

```moonbit
// Sagatavot determinētu ievades šķēlumu un izpildīt adaptīvu mikrobenchmarka taimēšanu
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Izvadīt JSON rādītājus baitu caurlaides formātā
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Saskarnes apraksts

### Adaptīvā mediānas taimēšana

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: ar vienu iepriekšējo sildījumu vai laika budžeta kalibrēšanu pielāgo iterāciju skaitu un atgriež `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: izmēra asinhronas slodzes katra cikla mediānas mikrosekunžu ilgumu

### Determinēti dati un JSON rādītāji

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: ģenerē atkārtojamu pseidogadījuma baitu secību, kas pieejama visos benchmarkos
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: izveido standarta benchmarka rezultātu JSON objektu

Sākotnējais kods un testi pieejami [bench](https://atomgit.com/anydb/api/tree/main/bench).
