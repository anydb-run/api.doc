# buf/bench

Высокапрадукцыйны набор для параўнальнага тэставання байтавых буфераў і сканавання без капіравання, які параўноўвае [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` і `ReadBuf`) са стандартнымі бібліятэкамі `@buffer.Buffer`, `BytesView` і рэалізацыямі скалярнага аналізу.

## Спосаб запуску

Запусціце рэлізныя бэнчмаркі ў асяроддзі Native або Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Запусціце бэнчмаркі праз сцэнарый і атрымаеце параўнальныя графікі або аналіз найбольш затрымліваных участкаў:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Правераныя аперацыі

- `push_u32_le_4k` / `push_u64_le_4k`: партыя запісу 32- і 64-бітных беззнакавых цэлых лікаў у малым эндаўтарадзе
- `push_bytes_64k` / `push_utf8_4k`: дадаванне вялікага зрэзу байтаў і запіс ASCII/UTF-8 радкоў з кадыраваннем
- `frame_mux_4k`: запіс шматкадравага бінарнага пакета з паўторным запаўненнем даўжыні (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: хуткае сканаванне ў `ReadBuf` аднаго байта (`\n`) і паслядоўнасці пераходу на новы радок (`\r\n`)
- `parse_i64_64x18`: партыя аналізу дзесяцічных цэлых лікаў у ASCII з дапамогай `ReadBuf::parse_ascii_int64`
