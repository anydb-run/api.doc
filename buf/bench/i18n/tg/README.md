# buf/bench

Маҷмӯи меъёрии баландмаҳсули буфери байтӣ ва сканеркунии бе нусхабардорӣ, ки [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` ва `ReadBuf`)-ро бо `@buffer.Buffer`-и китобхонаи стандартӣ, `BytesView` ва амалсозии таҳлили скалярӣ муқоиса мекунад.

## Тарзи иҷро

Меъёри release-ро дар Native ё Wasm-GC иҷро кунед:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Бо истифода аз скрипти меъёрӣ иҷро карда, диаграммаи муқоисавӣ ё таҳлили нуқтаҳои гармро бароварда кунед:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Бандҳои арзёбӣ

- `push_u32_le_4k` / `push_u64_le_4k`: навиштани дастагии ададҳои беаломати 32-битӣ ва 64-битӣ бо тартиби little-endian
- `push_bytes_64k` / `push_utf8_4k`: илова кардани пораи бузурги байтӣ ва навиштани рамзгузории сатрҳои ASCII/UTF-8
- `frame_mux_4k`: навиштани мураккаби бисёрчорчӯбаи бинарӣ бо пур кардани дарозӣ (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: сканеркунии баландсуръати якбайтаи (`\n`) ва рамзи гузариши сатр (`\r\n`) дар `ReadBuf`
- `parse_i64_64x18`: таҳлили дастагии ададҳои даҳии ASCII бо `ReadBuf::parse_ascii_int64`
