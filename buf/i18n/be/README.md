# buf

Бібліятэка нулявога капіравання з палягальнымі байтавымі буферамі, слізгаючымі паэтапнымі буферамі чытання і чытаннем-запісам цэлых лікаў у малым і вялікім эндах, якая падтрымлівае мэты Native, Wasm-GC, Wasm і JS.

З `FixedArray[Byte]` у якасці базавай суцэльнай сховішчы; баку запісу `ByteBuf` забяспечвае ўбудаваны запіс цэлых лікаў і запаўненне па адрасе, баку чытання `ReadBuf` — слізгаючае акно з амартызаванай лінейнай складанасцю і пошук цэлых лікаў, ASCII, UTF-8 і дэлімітараў радкоў без капіравання; пры знянагрузцы ён скарачае памер і вяртае памяць.

## Прыклад выкарыстання

Падключыце ў `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Выкарыстоўвайце `ByteBuf` для зборкі бінарнага паведамлення і запаўнення даўжыні, а `ReadBuf` — для паэтапнага разбору пакетаў даных:

```moonbit
// Стварыце буфер запісу з указанай ёмістасцю, паслядоўна запішыце ідэнтыфікатар, запасеную даўжыню і карысную нагрузку
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Выкарыстоўвайце слізгаючы буфер чытання для інкрэментальнага чытання палёў і дэлімітараў радкоў
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Апісанне інтэрфейсаў

### Буфер запісу

- `ByteBuf(capacity?)`: стварае буфер запісу з апцыянальнай пачатковай ёмістасцю
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: вяртаюць колькасць запісаных байтаў, базавую ёмістасць і `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`：Перавыкарыстанне буфера, карэкціроўка даўжыні або сцісканне ў стане спакою
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`：Дадаванне аднаго байта, фрагмента масіву з фіксаванай даўжынёй, `BytesView`, тэксту UTF-8 і дзесятковага цэлага без выдзялення памяці
- `utf8_byte_length(text)`：Вылічэнне без выдзялення памяці даўжыні UTF-8, якая супадае з колькасцю байтаў, запісаных у `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`：Дадаванне цэлых у малым парадку байтаў і запіс назад у месцы размяшчэння
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`：Дадаванне цэлых у вялікім парадку байтаў і запіс назад у месцы размяшчэння
- `view()` / `to_bytes()`：Вяртанне `BytesView` без капіравання для ўжо запісаных участкаў або экспарт нязменнага `Bytes`

### Буфер слізгаючага чытання

- `ReadBuf(warm_capacity?, max_idle_capacity?)`：Стварэнне патокавага буфера чытання з пастаяннай ёмістасцю і верхняй мяжай вяртання неактыўнай ёмістасці
- `push(chunk)` / `consume(n)` / `clear()`：Дадаванне фрагментаў, зрушэнне акна спажывання наперад і сцісканне да пастаяннай ёмістасці, калі спажыванне абнуляецца пасля перавышэння мяжы
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`：Запыт пра неспажываную вокну, падтрымка чытання па індыксавы, віджэт без капіравання і выцягванне байтаў
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`：Чытанне цэлых у вялікім і малым парадках байтаў без капіравання
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`：Аналіз знакавага дзесятковага ASCII-цэлага без выдзялення памяці на аснове SWAR з праверкай перапаўнення
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`：Праверка ASCII без капіравання, параўнанне з ігнаруваннем рэгістра і дэкадаванне ў радок
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`：Пошук пазіцый аднаго байта, CRLF і пустых радкоў

### Інструменты для фіксаванага буфера і пераўтварэння тэксту ў байты

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`：Чытанне цэлых па зададзеным зрушэнні ў `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`：Непасрэднае чытанне і запіс у малым парадку байтаў для `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`：Двухбаковае пераўтварэнне паміж байтамі Latin-1 і аднабайтавымі радкамі JS

## Ацэнка прадукцыйнасці

${ ./bench.md }

Крынічны код ацэнкі і сцэнарыя пабудовы графікаў — у [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
