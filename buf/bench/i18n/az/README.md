# buf/bench

Yüksək performanslı bayt buferləri və sıfır kopyalama skanlama benchmark dəsti; [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` və `ReadBuf`) standart kitabxananın `@buffer.Buffer`, `BytesView` və skalyar ayırma implementasiyaları ilə müqayisə olunur.

## İşəsalma qaydası

Native və ya Wasm-GC rejimində release benchmarkını işlədin：

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Benchmark skripti vasitəsilə işlədib müqayisə diaqramı və ya hotspot təhlili çıxarın：

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Qiymətləndirmə maddələri

- `push_u32_le_4k` / `push_u64_le_4k`：little-endian ardıcıllıqlı 32 bit və 64 bit işarəsiz tam ədədlərin toplu yazılması
- `push_bytes_64k` / `push_utf8_4k`：böyük bayt dilimlərinin əlavə edilməsi və ASCII/UTF-8 simvol sıralarının kodlaşdırılaraq yazılması
- `frame_mux_4k`：uzunluğun sonradan doldurulduğu (`patch_uint32_le`) çoxçərçivəli ikili paketlərin multipleks yazılması
- `find_byte_4k` / `find_crlf_4k`：`ReadBuf` vasitəsilə tək baytın (`\n`) və sətirsonu işarəsinin (`\r\n`) yüksək sürətlə skanlanması
- `parse_i64_64x18`：`ReadBuf::parse_ascii_int64` vasitəsilə ASCII onluq tam ədədlərin toplu ayırılması
