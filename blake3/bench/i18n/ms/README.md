# blake3/bench

Kit penanda aras prestasi cincangan kriptografi BLAKE3 dan penggabungan subpepohon berpasak, mengukur daya pemprosesan rentas sasaran serta membandingkannya dengan pustaka rasmi Rust `blake3` dan `b3_tree`.

Pustaka teras terletak di [blake3](https://github.com/anydb-run/api/tree/main/blake3), manakala alat penanda aras serba guna boleh dilihat di [bench](https://github.com/anydb-run/api/tree/main/bench).

## Cara Menjalankan

Jalankan penanda aras mod pelepasan di bawah Native atau Wasm-GC (mengeluarkan metrik JSON):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Jalankan kumpulan kawalan Rust dan penilaian komprehensif rentas sasaran MoonBit:

```bash
bun ./blake3/bench/script/run.js
```

Pratontonkan atau jana carta SVG perbandingan secara setempat, serta jalankan pensampelan titik panas dan analisis WAT:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Item Penilaian

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: daya pemprosesan cincangan tunggal `@blake3.hash` pada pelbagai saiz input
- `hash_blocks_4m`: masa yang diambil oleh `@blake3.hash_blocks` untuk mengeluarkan semua cincangan subblok pada muatan blok besar
- `merge_root`: masa yang diambil oleh `@blake3.merge_root` untuk melaksanakan penggabungan pokok Merkle ke atas tatasusunan cincangan subblok
