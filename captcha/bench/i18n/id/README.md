# captcha/bench

Suite tolok ukur performa ujung-ke-ujung untuk generasi captcha titik-pilih partikel cahaya, rendering partikel, pengodean animasi WebP, dan verifikasi klik.

Library inti berada di [captcha](https://github.com/anydb-run/api/tree/main/captcha), metrik perbandingan dapat dilihat pada bagian evaluasi performa di dokumentasi library inti.

## Cara Menjalankan

Menjalankan tolok ukur ujung-ke-ujung Native dan Wasm-GC:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Menjalankan tolok ukur perbandingan ujung-ke-ujung MoonBit dan Rust serta menghasilkan keluaran:

```bash
bun ./captcha/bench/script/run.js
```

Menganalisis fungsi hotspot menggunakan alat pengambilan sampel dan disasembli:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Item Evaluasi

- Generasi penuh tantangan: total waktu yang mencakup perencanaan tata letak, interpolasi cahaya langit, rendering partikel, dan pengodean animasi WebP
- Hanya rendering partikel: statistik terisolasi untuk tata letak `targets` serta waktu sintesis partikel dan latar belakang per bingkai
- Hanya derivasi target: evaluasi waktu derivasi koordinat murni menggunakan BLAKE3 dan WyRand
- Verifikasi klik: evaluasi konsumsi penyimpanan dan waktu verifikasi kecocokan area lingkaran
