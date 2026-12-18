# icode/bench

Suite benchmark serialisasi MoonBit, membandingkan performa dan ukuran `icode`, `moonbitlang/protobuf`, serta pustaka standar `@json` pada kumpulan data yang sama.

## Kumpulan Data Uji

- `log`: 10.000 log akses terstruktur
- `mesh`: 25.000 grid titik vertex segitiga 3D
- `minecraft_savedata`: 500 savegame pemain bersarang dalam
- `mk48`: 1.000 frame pembaruan entitas dan terrain real-time

## Menjalankan Evaluasi

Jalankan benchmark rilis secara terpisah di Native dan Wasm-GC:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Jalankan seluruh validasi round-trip kodek dan uji asap `@bench`:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Profiling Kinerja dan Pembuatan Grafik

Kumpulkan sampel titik panas Time Profiler Native (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Ekspor kode menengah teks Wasm-GC (WAT) untuk menganalisis inlining dan pemeriksaan batas:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Pratinjau lokal atau unggah grafik SVG perbandingan tiga pustaka lalu perbarui dokumen evaluasi:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
