# blake3/bench

BLAKE3 adalah suite benchmark kinerja hash kriptografi dan penggabungan subtrees berbalok, mengukur throughput lintas target dan membandingkannya dengan Rust `blake3` resmi serta `b3_tree`.

Library inti berada di [blake3](https://github.com/anydb-run/api/tree/main/blake3), sedangkan alat benchmark umum dapat dilihat di [bench](https://github.com/anydb-run/api/tree/main/bench).

## Cara Menjalankan

Jalankan benchmark release di bawah Native atau Wasm-GC (menghasilkan metrik JSON):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Jalankan grup kontrol Rust dan evaluasi komprehensif lintas target MoonBit:

```bash
bun ./blake3/bench/script/run.js
```

Pratinjau atau hasilkan diagram SVG perbandingan secara lokal, serta jalankan pengambilan sampel hotspot dan analisis WAT:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Item Evaluasi

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: throughput ringkasan tunggal `@blake3.hash` pada berbagai ukuran input
- `hash_blocks_4m`: waktu yang dibutuhkan `@blake3.hash_blocks` untuk menghasilkan semua hash subblok pada muatan berukuran besar
- `merge_root`: waktu yang dibutuhkan `@blake3.merge_root` untuk melakukan penggabungan pohon Merkle pada array ringkasan subblok
