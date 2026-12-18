# captcha/bench

Kit penanda aras prestasi hujung ke hujung untuk penjanaan CAPTCHA zarah bercahaya, pemaparan zarah, pengekodan animasi WebP, dan pengesahan klik.

Pustaka teras terletak di [captcha](https://github.com/anydb-run/api/tree/main/captcha); metrik perbandingan boleh didapati dalam bab penilaian prestasi pada dokumentasi pustaka teras.

## Cara menjalankan

Jalankan ujian penanda aras hujung ke hujung Native dan Wasm-GC:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Jalankan penanda aras perbandingan hujung ke hujung MoonBit dan Rust serta jana hasilnya:

```bash
bun ./captcha/bench/script/run.js
```

Gunakan alat pensampelan dan nyahhimpunan untuk menganalisis fungsi tumpuan:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Item penilaian

- Penjanaan penuh cabaran: jumlah masa yang diambil merangkumi perancangan susun atur, interpolasi cahaya langit, pemaparan zarah, dan pengekodan animasi WebP
- Pemaparan zarah sahaja: asingkan dan ukur masa susun atur `targets` serta sintesis zarah dan latar belakang bagi setiap bingkai
- Penurunan sasaran sahaja: nilai masa terbitan koordinat menggunakan BLAKE3 dan WyRand tulen
- Pengesahan klik: nilai penggunaan storan dan masa pengesahan hit domain bulatan
