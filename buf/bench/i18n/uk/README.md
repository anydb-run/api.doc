# buf/bench

Високопродуктивний набір бенчмарків для байтових буферів та сканування з нульовим копіюванням, що порівнює [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` та `ReadBuf`) із стандартними `@buffer.Buffer`, `BytesView` та реалізаціями скалярного розбору.

## Як запустити

Запустіть release-бенчмарки в середовищі Native або Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Запустіть бенчмарк-скрипт, щоб вивести порівняльні діаграми або проаналізувати гарячі точки:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Тестові завдання

- `push_u32_le_4k` / `push_u64_le_4k`: пакетне записування беззнакових 32- та 64-бітових цілих у форматі little-endian
- `push_bytes_64k` / `push_utf8_4k`: додавання великих байтових зрізів та записування кодованих ASCII/UTF-8 рядків
- `frame_mux_4k`: пакетне записування кількох бінарних кадрів із заповненням поля довжини (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: швидке сканування `ReadBuf` за окремим байтом (`\n`) та парою символів переводу рядка (`\r\n`)
- `parse_i64_64x18`: пакетний розбір десяткових цілих чисел ASCII за допомогою `ReadBuf::parse_ascii_int64`
