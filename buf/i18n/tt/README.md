# buf

Ноль-күчермәле киңәйтелә торган байт буферы, сөрелә торган агымлы уку буферы һәм зур/кече төгәллеләрдәге бөтен саннарны уку-язу китапханәсе; Native, Wasm-GC, Wasm һәм JS максатларын берьюлы хуплый.

Нигезендәге өзлексез саклау буларак `FixedArray[Byte]` кулланыла: язу ягындагы `ByteBuf` эчке бөтен саннар язуны һәм урынына кире тутыруны тәэмин итә, уку ягындагы `ReadBuf` уртача сызыкча вакытлы сөрелә торган тәрәзәне һәм ноль-күчермәле бөтен саннарны, ASCII, UTF-8 һәм юл аергычларын эзләүне тәэмин итә, буш вакытта исә күләмне киметеп хәмерне кире кайтара.

## Куллану мисалы

`moon.pkg` эченә кертегез:

```moonbit
import {
  "anydb/api/buf",
}
```

`ByteBuf` ярдәмендә бинар хәбәрне җыеп аның озынлыгын кире тутырыгыз, `ReadBuf` ярдәмендә мәгълүмат пакетларын агымлы рәвештә ачыклагыз:

```moonbit
// Күләм тәкъдиме буенча язу буферы булдырыгыз, билгеләгечне, урын тоткыч озынлыкны һәм йөкне эзлекле рәвештә языгыз
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Сөрелә торган уку буферы ярдәмендә кырларны һәм юл аергычларын өстәмәле рәвештә укугыз
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Интерфейслар аңлатмасы

### Язу буферы

- `ByteBuf(capacity?)`: ихтимал башлангыч күләм буенча язу буферы булдыра
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: язылган байтлар санын, нигезендәге күләмне һәм `FixedArray[Byte]` ны тикшерә
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: буферны яңадан куллану, озынлыкны үзгәртү яки буш вакытта күләмне киметү
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: бер байтны, даими озынлыктагы массив өзлеген, `BytesView` ны, UTF-8 текстын һәм нуль бүленешсез унлы бөтен санны өстәү
- `utf8_byte_length(text)`: `write_string_utf8` белән язылган текстка туры килүче UTF-8 озынлыгын нуль бүленешсез исәпләү
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: кече төгәллеләрдәге бөтен саннарны өстәү һәм урынына кире тутыру
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: зур төгәллеләрдәге бөтен саннарны өстәү һәм урынына кире тутыру
- `view()` / `to_bytes()`: язылган өлешнең ноль-күчермәле `BytesView` ны кайтара яки үзгәртелмәс `Bytes` итеп экспортлый

### Сөрелә торган уку буферы

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: даими сакланган күләм һәм буш вакытта кире кайтару чиге булган агымлы уку буферы булдыра
- `push(chunk)` / `consume(n)` / `clear()`: өстәмә бүлекләр өсти, куллану тәрәзәсен алга күчерә һәм күләм чиге утканнан соң куллану нульгә төшкәч, күләмне киметеп даими сакланган күләмгә кире кайтара
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: укылмаган тәрәзәне тикшерә, күрсәткеч буенча укуны, ноль-күчермәле күренеш кисемтәләрен һәм байтларны алып чыгаруны хуплый
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: күчермәсез зур һәм кече төгәллеләрдәге бөтен саннарны уку
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: SWAR нигезендә нуль бүленешсез тамгалы унлы ASCII бөтен саннарын ачыклау һәм артык зурлыкны тикшерү
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: ноль-күчермәле ASCII тикшерүе, регистрны исәпкә алмыйча чагыштыру һәм юлны декодлау
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: бер байтны, CRLF ны һәм буш юл аергычларын эзләү

### Даими буферлар һәм текст-байтларны үзара әйләндерү кораллары

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: `BytesView` ның билгеләнгән тайпылышындагы бөтен саннарны уку
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: `FixedArray[Byte]` өчен кече төгәллеләрдә турыдан-туры уку һәм язу
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Latin-1 байтлары белән бер байтлы JS юлларын үзара әйләндерү

## Җитештерүчәнлек бәяләве

${ ./bench.md }

Бәяләү чыганак коды һәм графиклар скрипты [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench) бүлегендә.
