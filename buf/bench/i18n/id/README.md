# buf/bench

Rangkaian tolok ukur performa tinggi untuk buffer byte dan pemindaian zero-copy, membandingkan [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` dan `ReadBuf`) dengan pustaka standar `@buffer.Buffer`, `BytesView`, serta implementasi parsing skalar.

## Cara Menjalankan

Jalankan tolok ukur rilis di lingkungan Native atau Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Jalankan melalui skrip tolok ukur untuk menghasilkan diagram perbandingan atau menganalisis hotspot:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Item Evaluasi

- `push_u32_le_4k` / `push_u64_le_4k`: Penulisan massal integer tanpa tanda 32-bit dan 64-bit dalam urutan little-endian
- `push_bytes_64k` / `push_utf8_4k`: Penambahan irisan byte berukuran besar serta penulisan pengodean string ASCII/UTF-8
- `frame_mux_4k`: Penulisan multipleks paket biner multi-frame dengan pengisian kembali panjang (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: Pemindaian berkecepatan tinggi pada `ReadBuf` untuk satu byte (`\n`) dan baris baru (`\r\n`)
- `parse_i64_64x18`: Parsing massal integer desimal ASCII menggunakan `ReadBuf::parse_ascii_int64`
