# buf/bench

Kit penanda aras penimbal bait berprestasi tinggi dan imbasan tanpa salinan, yang membandingkan [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` dan `ReadBuf`) dengan `@buffer.Buffer` dan `BytesView` pustaka standard serta pelaksanaan penghuraian skalar.

## Cara menjalankan

Jalankan penanda aras release dalam Native atau Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Jalankan skrip penanda aras untuk mengeluarkan carta perbandingan atau memprofilkan titik panas:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Item penilaian

- `push_u32_le_4k` / `push_u64_le_4k`: Penulisan berkelompok integer tanpa tanda 32 bit dan 64 bit dalam susunan little-endian
- `push_bytes_64k` / `push_utf8_4k`: Penambahan hirisan bait bersaiz besar dan penulisan rentetan dengan pengekodan ASCII/UTF-8
- `frame_mux_4k`: Penulisan pemultipleksan pakej binari berbilang bingkai dengan pengisian semula panjang (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: Imbasan berkelajuan tinggi `ReadBuf` bagi satu bait (`\n`) dan penanda baris baharu (`\r\n`)
- `parse_i64_64x18`: `ReadBuf::parse_ascii_int64` menghurai integer perpuluhan ASCII secara berkelompok
