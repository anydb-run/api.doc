# buf

Библиотека за скалабилне бајферске бафере без копирања, клизни токовни бафери за читање и читање/писање целобројних вредности у мало- и великоендијанском формату, која истовремено подржава циљеве Native, Wasm-GC, Wasm и JS.

Као основни непрекинути складишни простор користи се `FixedArray[Byte]`. На страни писања, `ByteBuf` обезбеђује уграђено уписивање целобројних вредности и попуњавање на месту, док на страни читања `ReadBuf` обезбеђује клизни прозор са амортизованим линеарним временом, као и претрагу целобројних вредности, ASCII-ја, UTF-8-а и ознака краја реда без копирања. Када бафер не буде коришћен, смањује се капацитет и враћа меморија.

## Пример употребе

Увести у `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Користити `ByteBuf` за склапање бинарних порука и попуњавање дужине, а `ReadBuf` за токовно парсирање пакета података:

```moonbit
// Направити бафер за писање према задатој капацитетности, затим редом уписати ознаку, резервисано место за дужину и оптерећење
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Користити клизни бафер за читање како би се поља и ознаке краја реда читали инкрементално
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Опис интерфејса

### Бафер за писање

- `ByteBuf(capacity?)`: Направити бафер за писање са опционалном почетном капацитетношћу
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: Извештава о броју уписаних бајтова, основној капацитетности и `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: Поново користити бафер, подешавати дужину или смањивати капацитет када не буде коришћен
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: Додати један бајт, део фиксне дужине, `BytesView`, UTF-8 текст и децимални целоброј без алокације
- `utf8_byte_length(text)`: Без алокације израчунати дужину UTF-8-а која одговара бајтовима које уписује `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: Додати малоендијанске целобројне вредности и попуњавати их на месту
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: Додати великоендијанске целобројне вредности и попуњавати их на месту
- `view()` / `to_bytes()`: Вратити `BytesView` без копирања који обухвата уписани опсег или извести непроменљив `Bytes`

### Клизни бафер за читање

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: Направити токовни бафер за читање са сталном капацитетношћу и горњом границом враћања меморије када не буде коришћен
- `push(chunk)` / `consume(n)` / `clear()`: Додати нове сегменте, померити прозор за читање напред, а када капацитет буде прекорачен и потрошено све, смањити капацитет и вратити се на сталну капацитетност
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: Извештава о непрочитаном прозору, подржава читање по индексу, извлачење прегледа без копирања и издвајање бајтова
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: Читати велико- и малоендијанске целобројне вредности без копирања
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: Парсирати означени децимални ASCII целоброј без алокације помоћу SWAR-а и проверити преливање
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: Проверити ASCII без копирања, упоредити занемарујући велике и мале слова и декодирати строку
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: Пронаћи позицију једног бајта, CRLF-а или празног реда

### Алати за рад са фиксним баферима и претварање бајтова у текст

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: Прочитати целобројне вредности на задатој офсетној позицији у `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: Директно читати и писати малоендијанске целобројне вредности у `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Двосмерна претворба Latin-1 бајтова и JS стрингова са једнобајтним знаковима

## Оцена перформанси

${ ./bench.md }

Изворни код за оцењивање и скрипте за цртање графикона налазе се у [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
