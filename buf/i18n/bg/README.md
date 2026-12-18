# buf

Библиотека за байфови буфери с нулево копиране, плъзгащо се буфериране за потоково четене и четене/запис на целочислени стойности в малък и голям край, поддържаща едновременно цели Native, Wasm-GC, Wasm и JS.

Използва `FixedArray[Byte]` като непрекъснато съхранение на ниско ниво. От страна на записването `ByteBuf` предлага вграден запис на цели числа и обратно запълване на място, а от страна на четенето `ReadBuf` предоставя плъзгащ се прозорец с амортизирано линейно време и нулево копиране при търсене на цели числа, ASCII, UTF-8 и разделители на редове; при бездействие също намалява размера и връща паметта.

## Пример за употреба

Внесете в `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Използвайте `ByteBuf` за изграждане на бинарни съобщения и обратно запълване на дължината, а `ReadBuf` за потоково разчитане на пакетите:

```moonbit
// Създайте буфер за запис според зададения капацитет и последователно запишете идентификатор, резервирана дължина и полезния товар
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Използвайте плъзгащия се буфер за четене, за да разчитате полетата и разделителите на редове инкрементално
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Описание на интерфейсите

### Буфер за запис

- `ByteBuf(capacity?)`: Създава буфер за запис с опционален начален капацитет
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: Връщат броя на записаните байтове, базовия капацитет и `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: Позволяват повторно използване на буфера, промяна на дължината или намаляване на размера при бездействие
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: Добавят единичен байт, фрагмент с фиксирана дължина от масив, `BytesView`, UTF-8 текст и десетично цяло число без аллокация
- `utf8_byte_length(text)`: Изчислява без аллокация дължината в UTF-8, съответстваща на `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: Добавяне на целочислени стойности в малък край и обратно запълване на място
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: Добавяне на целочислени стойности в голям край и обратно запълване на място
- `view()` / `to_bytes()`: Връщат `BytesView` с нулево копиране на вече записания диапазон или експортират непроменлив `Bytes`

### Плъзгащ се буфер за четене

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: Създава буфер за потоково четене с постоянен капацитет и горна граница за освобождаване при бездействие
- `push(chunk)` / `consume(n)` / `clear()`: Добавят нови фрагменти, преместват напред прозореца за четене и намаляват капацитета до постоянния при нулиране след превишаване на лимита
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: Връщат информация за непрочетения прозорец, поддържат четене по индекс, нулево копиране на прегледи и извличане на байтове
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: Четене на целочислени стойности в голям и малък край без копиране
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: Разчитат без аллокация знакови десетични ASCII числа с помощта на SWAR и проверяват за преливане
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: Нулево копиране при проверка на ASCII, сравнение без отчитане на регистра и декодиране на строки
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: Намират позиция на единичен байт, CRLF и празен ред

### Инструменти за фиксирани буфери и преобразуване на текстови байтове

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: Четат целочислени стойности от зададено отместване в `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: Директно четене и запис в малък край за `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Двупосочно преобразуват между байтове Latin-1 и еднобайтови JS строки

## Оценка на производителността

${ ./bench.md }

Изходният код за оценяване и скриптовете за графики са в [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
