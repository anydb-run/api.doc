# captcha

Pustaka pembuatan dan verifikasi CAPTCHA partikel cahaya yang dapat dipilih secara interaktif, mendukung target Native, Wasm, Wasm-GC, dan JS secara simultan.

Gambar tantangan dirender sebagai animasi WebP dinamis. Secara internal bergantung pada [webp](https://github.com/anydb-run/api/tree/main/webp) untuk pengodean animasi lossy, serta menggunakan derivasi kunci deterministik [blake3](https://github.com/anydb-run/api/tree/main/blake3) dan aliran pseudorandom WyRand untuk memastikan area hit stateless yang konsisten per koordinat dengan implementasi Rust.

## Contoh Penggunaan

Impor di `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha",
}
```

Membuat CAPTCHA, merender petunjuk interaktif, serta menyimpan dan memverifikasi klik pengguna secara asinkron:

```moonbit
// Fungsi murni tanpa I/O (cocok untuk skenario di mana host mengendalikan penyimpanan asinkron secara mandiri)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// Host menulis ke penyimpanan secara asinkron, menghapus seed secara atomik saat verifikasi, lalu mencocokkan koordinat klik
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Cara Store asinkron (mendukung penangguhan coroutine untuk terhubung ke penyimpanan backend)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Membuat tantangan dan menulis ke store secara asinkron (dengan waktu kedaluwarsa tingkat detik ttl_s~)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips berupa grafik petunjuk SVG terurut, ch.rounds[0].webp berupa aliran byte WebP dinamis

// Saat verifikasi, memicu konsumsi del(seed) secara atomik, lalu mencabut seed setelah validasi
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Menggunakan fungsi independen untuk menurunkan area hit atau menghasilkan tantangan satu putaran:

```moonbit
// Hanya menurunkan titik verifikasi, tanpa melakukan rendering gambar
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Merender secara independen grafik interaktif dan WebP dinamis untuk putaran tertentu
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Deskripsi Antarmuka

### Kontrak Penyimpanan Asinkron

- `Store`: Trait penyimpanan status tantangan sekali pakai berbasis coroutine asinkron, mencakup `async fn put(Self, Bytes, ttl_s~ : Int32)` (menulis seed beserta waktu kedaluwarsa tingkat detik) dan `async fn del(Self, Bytes) -> Bool` (menghapus secara atomik dan mengembalikan apakah seed masih valid)
- `MemStore(max_entries?, now_ms?)`: Implementasi referensi `Store` berbasis pemetaan memori, mendukung batas maksimum entri dan callback jam kustom

### Titik Masuk Pembuatan dan Verifikasi

- `Config` / `Config::default()`: Mengonfigurasi lebar dan tinggi kanvas, kualitas pengodean, waktu kedaluwarsa, jumlah putaran, serta toleransi hit
- `create_challenge(cfg, salt, seed)`: Fungsi murni tanpa I/O, menghasilkan `Challenge` yang mencakup semua putaran
- `verify_clicks(cfg, salt, seed, clicks)`: Fungsi murni tanpa I/O, memverifikasi koordinat klik dan status hit area lingkaran tanpa alokasi tambahan
- `Captcha(store, salt, config?)`: Mengikat nilai salt `salt` deployment, konfigurasi opsional `Config`, dan backend penyimpanan, serta memverifikasi parameter
- `Captcha::create_with_seed(seed)`: Secara asinkron menghasilkan `Challenge` dan menulis ke `store` melalui `put(seed, ttl_s~)`
- `Captcha::verify(seed, clicks)`: Memicu pemanggilan konsumsi `del(seed)` secara atomik dan memverifikasi koordinat klik
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: Mengembalikan semua `Target` (pusat lingkaran dan radius hit) berdasarkan algoritma tata letak deterministik, serta menentukan apakah koordinat termasuk area hit
- `generate_round(cfg, salt, seed, round_idx)`: Merender secara independen gambar `Round` satu putaran beserta petunjuk SVG-nya

### Konstanta dan Kesalahan

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: batasan untuk panjang salt, panjang seed, masa berlaku default, jumlah maksimum seed yang di-cache secara default, dan jumlah putaran maksimum
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`, menyediakan metode `message()`

## Desain Arsitektur

- Derivasi kriptografis deterministik: Menggunakan `hash_uint64_block` dari [blake3](https://github.com/anydb-run/api/tree/main/blake3) untuk menurunkan seed tanpa alokasi di dalam register skalar, dikombinasikan dengan `WyRand` untuk memastikan konsistensi koordinat hit lintas backend
- Latar belakang cahaya langit dan batch partikel: Distribusi partikel menggunakan array struct untuk prekomputasi komponen fase sinus dan kosinus. Backend Native mempercepat penggambaran cahaya langit serta pencampuran bintik cahaya tanpa percabangan untuk ARM64 NEON dan x86_64 AVX2 melalui ekstensi C/SIMD. Backend lainnya menjalankan jalur skalar atau SWAR dan menyingkirkan area yang tidak terlihat berdasarkan kotak pembatas

## Penilaian Kinerja

${ ./bench.md }

Konfigurasi program tolok ukur dan profil waktu eksekusi dapat dilihat di [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench).
