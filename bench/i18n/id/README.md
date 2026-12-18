# bench

Pustaka bantuan microbenchmark performa yang dapat dibagikan antar subpaket, menyediakan timer median adaptif, pembuat data uji deterministik, dan alat pemformatan metrik JSON, serta mendukung target Native, Wasm, Wasm-GC, dan JS.

## Contoh penggunaan

Masukkan ke dalam `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Gunakan timer median adaptif untuk mengukur waktu eksekusi kernel sinkron dan asinkron, lalu keluarkan metrik terstruktur yang seragam:

```moonbit
// Siapkan irisan input deterministik dan jalankan penentuan waktu microbenchmark adaptif
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Keluarkan metrik JSON dalam format throughput per byte
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Deskripsi antarmuka

### Penentuan waktu median adaptif

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: melakukan kalibrasi jumlah iterasi melalui satu kali pemanasan atau alokasi waktu, lalu mengembalikan `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: mengukur waktu median mikrosekon per putaran untuk beban kerja asinkron

### Data deterministik dan metrik JSON

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: menghasilkan urutan byte pseudorandom yang dapat direproduksi di seluruh pengujian benchmark
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: membangun objek JSON hasil benchmark standar

Kode sumber dan pengujian dapat dilihat di [bench](https://atomgit.com/anydb/api/tree/main/bench).
