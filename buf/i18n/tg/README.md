# buf

Китоби буфери байти васеъшавандаи бе нусхабардорӣ, буфери хондани ҷараёнии лағжанда ва хондану навиштани ададҳои бутун бо тартиби байтҳои хурду калон, ки ҳамзамон ҳадафҳои Native, Wasm-GC, Wasm ва JS-ро дастгирӣ мекунад.

Аз `FixedArray[Byte]` ҳамчун захираи пайдарпайи поёнӣ истифода мекунад; дар ҷониби навиштан `ByteBuf` навиштани дохилии ададҳои бутун ва пуркунии ҷойивазкуниро фароҳам меорад, дар ҷониби хондан бошад `ReadBuf` тирезаи лағжанда бо вақти хаттии миёна ва ҷустуҷӯи бе нусхабардории ададҳои бутун, ASCII, UTF-8 ва аломатҳои ҷудокунандаи сатрҳоро таъмин мекунад; ҳангоми холӣ шудан андозаро кам карда, хотираро бармегардонад.

## Мисоли истифода

Дар `moon.pkg` ворид кунед:

```moonbit
import {
  "anydb/api/buf",
}
```

Барои ташкили паёми байнӣ ва пуркунии дарозии он аз `ByteBuf` ва барои таҳлили ҷараёнии бастаҳои додаҳо аз `ReadBuf` истифода баред:

```moonbit
// Тибқи ишораи ҳаҷм буфери навиштаро меафрӯзанд, ба тартиб аломат, дарозии ҷойгиран ва борро менависад
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Бо истифода аз буфери хондани лағжанда майдонҳо ва ҷудокунакони сатрро қатъ-қатъ мехонад
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Тавзеҳи интерфейс

### Буфери навиштан

- `ByteBuf(capacity?)`: Тибқи ҳаҷми ибтидоии ихтиёрӣ буфери навиштаро меафрӯзад
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: Шумораи байтҳои навиштаро, ҳаҷми асосиро ва `FixedArray[Byte]`-ро меомӯзад
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: Буферро аз нав истифода мебарад, дарозиро танзим мекунад ё ҳангоми холӣ будан ҳаҷмро хурд мекунад
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: Як байт, порчаи массиви дарозии собит, `BytesView`, матни UTF-8 ва адади даҳии ASCII-ро бе ҷудокунии хотира илова мекунад
- `utf8_byte_length(text)`: Бе ҷудокунии хотира дарозии UTF-8-ро ҳисоб мекунад, ки бо байтҳои `write_string_utf8` мувофиқат мекунад
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: Ададҳои бутунро ба тарзи little-endian илова мекунад ва дар ҷойи аслӣ пур мекунад
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: Ададҳои бутунро ба тарзи big-endian илова мекунад ва дар ҷойи аслӣ пур мекунад
- `view()` / `to_bytes()`: Биди бе нусхабардории `BytesView`-ро барои қисми навиштаро бармегардонад ё `Bytes`-и тағйирнопазирро содир мекунад

### Бу

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: Буфери хондани ҷорӣшаванда бо ҳаҷми доимӣ ва сатҳи максималии озодкунии дар ҳолати бекорӣ
- `push(chunk)` / `consume(n)` / `clear()`: Илова кардани қисмҳо, интиқоли равони истеъмол ба пеш ва вақти истеъмол пас аз гузаштани сарҳад ба сифр расидан, кам шудан ба ҳаҷми доимӣ
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: Солиҳи хонда нашуда, хондан бо индекс, буриши намуд бе нусхабардорӣ ва ҷудокунии байтҳо
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: Хондани рақамҳои бузург-оҳанг ва хурд-оҳанг бе нусхабардорӣ
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: Таҳлили рақамҳои даҳии ASCII бо аломат ва санҷиши зарбазадан бар асоси SWAR бе тақсимот
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: Санҷиши ASCII бе нусхабардорӣ, муқоиса бе назар ба болохат ва похат ва декодир кардани матн
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: Ёфтани мавқеи ҷудокунандаи як байт, CRLF ва сатри холӣ

### Вазифаҳои табдили байтҳои матн ва буфери собит

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: Хондани рақамҳо дар ҷои ҷобазидашудаи `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: Хондан ва навиштани мустақими хурд-оҳанг барои `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Табдили дунамо байни байтҳои Latin-1 ва матнҳои якбайтии JS

## Арзиёби суръати кори

${ ./bench.md }

Манбаи коди арзиёбӣ ва скриптҳои расмкӣ дар [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
