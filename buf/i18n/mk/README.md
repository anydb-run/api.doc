# buf

Библиотека за скалабилни бајт-буфери без копирање, клизни стримни читајки буфери и читање/пишување целобројни вредности во мал- и голем-ендијан формат, со поддршка за Native, Wasm-GC, Wasm и JS цели.

Користи `FixedArray[Byte]` како основно непрекинчено складирање; пишувањето преку `ByteBuf` нуди вградено пишување на цели и пополнување на местото, а читањето преку `ReadBuf` нуди клизно прозорче со амортизирано линеарно време и пребарување на цели, ASCII, UTF-8 и делители на редови без копирање, со намалување и враќање меморија при неактивност.

## Пример за употреба

Внесете го во `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Користете `ByteBuf` за составување бинарни пораки и пополнување на должината, а `ReadBuf` за стримно парсирање на пакетите со податоци:

```moonbit
// Создадете пишувачки буфер според наведен капацитет и последователно запишете ознака, местодржач за должината и корисни податоци
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Користете клизен читајки буфер за постепено читање на полињата и делителите на редови
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Опис на интерфејсот

### Пишувачки буфер

- `ByteBuf(capacity?)`: создава пишувачки буфер со опционален почетен капацитет
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: ги враќаат бројот на запишани бајти, основниот капацитет и `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: реупотреба на буферот, прилагодување на должината или намалување при неактивност
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: додава еден бајт, фрагмент со фиксна должина, `BytesView`, UTF-8 текст и децимален цел број без алокација
- `utf8_byte_length(text)`: без алокација ја пресметува UTF-8 должината конзистентна со бајтите од `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: додавање и пополнување на местото на мал-ендијан цели
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: додавање и пополнување на местото на голем-ендијан цели
- `view()` / `to_bytes()`: враќа `BytesView` без копирање за запишаниот опсег или извози непроменлив `Bytes`

### Клизен читајки

- `ReadBuf(warm_capacity?, max_idle_capacity?)`：создава стриминг бафер за читање со траен капацитет и горна граница за враќање на неискористениот простор
- `push(chunk)` / `consume(n)` / `clear()`：додава фрагменти, го поместува прозорецот за консумирање напред и, кога ќе се надмине лимитот и консумирањето се нулира, го намалува капацитетот до траената вредност
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`：проверка на непрочитаниот прозорец, читање по индекс, нула-копирачки исечоци од погледот и извлекување бајти
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`：читање на цели броеви во голем и мал редослед без копирање
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`：парсирање на цел броеви со знак во десетичен ASCII систем без алокација, засновано на SWAR, со проверка за прелевање
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`：проверка на ASCII без копирање, споредба без разликување на големи и мали букви и декодирање во текст
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`：пронаоѓање на позицијата на еден бајт, CRLF и празен ред

### Алатки за фиксиран бафер и конверзија на текстуални бајти

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`：читање на цел број на зададена позиција во `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`：директно читање и пишување во мал редослед за `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`：двонасочна конверзија меѓу Latin-1 бајти и еднобајтни JS текстови

## Оцена на перформанси

${ ./bench.md }

Изворниот код за оцената и скриптите за цртање се наоѓаат во [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
