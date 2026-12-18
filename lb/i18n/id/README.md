# lb

Pustaka algoritma penyeimbangan beban dan eksponensial backoff yang diimplementasikan sepenuhnya dengan MoonBit, tanpa dependensi eksternal, serta mendukung target Native, Wasm-GC, Wasm, dan JS.

Mengekstraksi algoritma polling berbobot mulus, pengacakan dengan probabilitas sama dan berbobot, serta eksponensial backoff terpotong dengan jitter. Algoritma ini tidak terikat pada jam sistem atau sumber acak, sehingga memudahkan pengujian deterministik dan penggunaan lintas platform.

## Contoh penggunaan

Impor di `moon.pkg`:

```moonbit
import {
  "anydb/api/lb",
}
```

Konfigurasikan penjadwal eksponensial backoff dan polling berbobot mulus:

```moonbit
// Menghitung penundaan koneksi ulang untuk percobaan ke-attempt, dibatasi oleh batas atas dan menerapkan strategi jitter
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Membuat penjadwal polling berbobot mulus berdasarkan bobot
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Menghitung urutan failover untuk subpotong node kandidat secara in-place
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algoritma dan fitur

- `Swrr` menggunakan jalur cepat polling kursor waktu konstan ketika semua bobot node sama; saat bobot tidak sama, algoritma ini mempertahankan distribusi yang mulus untuk menghindari lonjakan berturut-turut pada node berbobot tinggi
- `Swrr::order_subset`, `uniform_shuffle`, dan `weighted_shuffle` semuanya mendukung penataan ulang in-place berdasarkan rentang indeks tanpa mengalokasikan subpotong tambahan
- `Backoff::delay_ms` menggunakan operasi bitwise untuk memotong batas atas dan aritmetika `Int64` guna mencegah overflow pergeseran, serta mendukung jitter `None`, `Full`, dan `Equal`

## Deskripsi antarmuka

### Eksponensial backoff terpotong

- `Jitter`: enumerasi mode jitter (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: membuat konfigurasi dan menghitung penundaan dalam milidetik

### Polling berbobot mulus dan pengacakan

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: membuat dan mengatur ulang status penjadwalan
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: memilih node berikutnya atau menentukan urutan prioritas untuk subpotong kandidat
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: pengacakan tanpa pengembalian dengan bobot sama dan berbobot

### Jenis kesalahan

- `LbError`: mencakup `InvalidBackoff` dan `InvalidWeights`, serta menyediakan metode `message()`

Kode sumber dan pengujian tersedia di [lb](https://github.com/anydb-run/api/tree/main/lb).
