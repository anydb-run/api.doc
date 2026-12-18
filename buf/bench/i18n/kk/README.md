# buf/bench

Жоғары өнімді байттық буферлер мен нөлдік көшіру сканерлеуінің салыстырмалы сынақ жиынтығы: [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` және `ReadBuf`) стандартты кітапхананың `@buffer.Buffer`, `BytesView` және скалярлық талдау іске асырылымдарымен салыстырылады.

## Іске қосу тәсілі

Native немесе Wasm-GC режимінде release нұсқасындағы салыстырмалы сынақты іске қосу:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Салыстырмалы сынақ скрипті арқылы іске қосып, салыстыру диаграммасын немесе ең көп уақыт алатын бөліктердің талдауын шығару:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Бағалау баптары

- `push_u32_le_4k` / `push_u64_le_4k`: кіші эндіанды 32 биттік және 64 биттік таңбасыз бүтін сандарды топтап жазу
- `push_bytes_64k` / `push_utf8_4k`: байттардың ірі кесіндісін қосу және ASCII/UTF-8 жолдарын кодтап жазу
- `frame_mux_4k`: ұзындығын кейіннен толтырумен (`patch_uint32_le`) бірнеше кадрлы бинарлық пакеттерді мультиплекстеп жазу
- `find_byte_4k` / `find_crlf_4k`: `ReadBuf` арқылы бір байтты (`\n`) және жол ауыстыру белгісін (`\r\n`) жоғары жылдамдықпен сканерлеу
- `parse_i64_64x18`: `ReadBuf::parse_ascii_int64` арқылы ASCII ондық бүтін сандарын топтап талдау
