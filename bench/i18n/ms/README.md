# bench

Library utiliti mikrobenchmark prestasi yang dikongsi merentas subpaket, menyediakan pemasa median adaptif, pembina data ujian deterministik dan alat penformatan metrik JSON, menyokong sasaran Native, Wasm, Wasm-GC dan JS.

## Contoh Penggunaan

Import dalam `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Gunakan pemasa median adaptif untuk mengukur masa teras sinkron dan asinkron, serta hasilkan metrik terstruktur yang seragam:

```moonbit
// Sediakan slais input deterministik dan jalankan pemasa mikrobenchmark adaptif
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Hasilkan metrik JSON dalam format throughput bait
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Penerangan Antara Muka

### Pemasa Median Adaptif

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: Kalibrasi bilangan iterasi melalui pemanasan tunggal atau bajet masa, kemudian mengembalikan `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: Mengukur masa median mikrosaet setiap pusingan untuk beban kerja asinkron

### Data Deterministik dan Metrik JSON

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: Menghasilkan jana urutan pseudo-acak bait yang boleh diulang gunakan merentas benchmark
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: Membina objek JSON hasil benchmark piawai

Rujuk kod sumber dan ujian di [bench](https://atomgit.com/anydb/api/tree/main/bench).
