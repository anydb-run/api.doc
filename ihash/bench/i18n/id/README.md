# ihash/bench

Rangkaian tolok ukur hash berkecepatan tinggi non-kriptografis dan pembangkitan aliran kunci, membandingkan throughput [ihash](https://github.com/anydb-run/api/tree/main/ihash) dengan `Hasher` dari pustaka standar MoonBit serta implementasi referensi Rust.

## Cara Menjalankan

Jalankan tolok ukur rilis di bawah Native atau Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Jalankan grup kontrol Rust dan evaluasi komprehensif lintas target MoonBit:

```bash
bun ./ihash/bench/script/run.js
```

Pratinjau atau hasilkan diagram SVG perbandingan, serta jalankan profil performa:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Item Evaluasi

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: perbandingan throughput ringkasan antara `@ihash.hash64` dan `Hasher` pustaka standar pada berbagai panjang input byte
- `stream_1m`: throughput `@ihash.Stream::fill` untuk menghasilkan aliran kunci pseudo-acak 1 MiB secara berkelanjutan
