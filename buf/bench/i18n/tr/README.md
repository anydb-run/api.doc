# buf/bench

Yüksek performanslı bayt tamponu ve sıfır kopyalı tarama benchmark paketi; [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` ve `ReadBuf`) ile standart kütüphane `@buffer.Buffer`, `BytesView` ve skaler ayrıştırma uygulamalarını karşılaştırır.

## Çalıştırma Yöntemi

Native veya Wasm-GC altında release benchmark çalıştırın:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Benchmark betiğiyle çalıştırıp karşılaştırma grafikleri veya sıcak nokta analizleri üretin:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Değerlendirme Kalemleri

- `push_u32_le_4k` / `push_u64_le_4k`: Little-endian 32 ve 64 bit işaretsiz tamsayıların toplu yazımı
- `push_bytes_64k` / `push_utf8_4k`: Büyük bayt dilimlerinin eklenmesi ve ASCII/UTF-8 dize kodlamasıyla yazma
- `frame_mux_4k`: Uzunluk geri yaması (`patch_uint32_le`) içeren çoklu çerçeve ikili paketlerin çoklama yazımı
- `find_byte_4k` / `find_crlf_4k`: `ReadBuf` ile tek bayt (`\n`) ve satır sonu (`\r\n`) için yüksek hızlı tarama
- `parse_i64_64x18`: `ReadBuf::parse_ascii_int64` ile ASCII ondalık tamsayıların toplu ayrıştırılması
