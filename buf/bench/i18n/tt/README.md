# buf/bench

Югары җитештерүчәнлекле байт буферлары һәм нуль күчерүле сканерлау эталон тест җыелмасы: [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` һәм `ReadBuf`) стандарт китапханәнең `@buffer.Buffer`, `BytesView` һәм скаляр аңлату эшкәртмәләре белән чагыштыра.

## Эшләтү ысулы

Native яки Wasm-GC шартларында release эталон тестын эшләтегез:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Эталон тест скрипты аша эшләтеп, чагыштыру диаграммасын яки иң күп вакыт алынган урыннарның профилен чыгарыгыз:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Бәяләү проектлары

- `push_u32_le_4k` / `push_u64_le_4k`: кече тәртипте 32 битле һәм 64 битле тамырсыз бөтен саннарны пакетлап язу
- `push_bytes_64k` / `push_utf8_4k`: байтларның зур кисәкләрен өстәү һәм ASCII/UTF-8 юлларын кодлап язу
- `frame_mux_4k`: озынлыкны соңыннан тутыру (`patch_uint32_le`) белән берничә кадрлы бинар пакетларны мультиплекслап язу
- `find_byte_4k` / `find_crlf_4k`: `ReadBuf` аша бер байт (`\n`) һәм юл алыштыру билгесен (`\r\n`) югары тизлектә эзләү
- `parse_i64_64x18`: `ReadBuf::parse_ascii_int64` аша ASCII унлы саннарны пакетлап аңлату
