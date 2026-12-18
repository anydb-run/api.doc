# buf

Библиотека расширяемых байтовых буферов с нулевым копированием, скользящих потоковых буферов чтения и чтения/записи целых чисел в форматах little-endian и big-endian, поддерживающая цели Native, Wasm-GC, Wasm и JS.

В качестве базового непрерывного хранилища используется `FixedArray[Byte]`. На стороне записи `ByteBuf` обеспечивает встроенное написание целых чисел и заполнение по смещению, а на стороне чтения `ReadBuf` предоставляет скользящее окно с амортизированным линейным временем и поиск целых чисел, ASCII, UTF-8 и разделителей строк без копирования; в режиме простоя буфер сжимается и возвращает память.

## Пример использования

Подключите в `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Используйте `ByteBuf` для сборки бинарного сообщения с последующим заполнением длины, а `ReadBuf` — для потокового разбора пакетов данных:

```moonbit
// Создайте буфер для записи с указанием ёмкости, последовательно запишите идентификатор, длину заполнителя и полезную нагрузку
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Используйте скользящий буфер чтения для инкрементного чтения полей и разделителей строк
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Описание интерфейсов

### Буфер для записи

- `ByteBuf(capacity?)`: создаёт буфер для записи с необязательной начальной ёмкостью
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: возвращают количество записанных байтов, базовую ёмкость и `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: повторно используют буфер, изменяют длину или сжимают в режиме простоя
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: добавляют один байт, фрагмент массива фиксированной длины, `BytesView`, UTF-8-текст и десятичное целое без выделения памяти
- `utf8_byte_length(text)`: без выделения памяти вычисляет длину UTF-8, эквивалентную числу байтов при вызове `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: добавляют целые числа в формате little-endian и заполняют их по смещению
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: добавляют целые числа в формате big-endian и заполняют их по смещению
- `view()` / `to_bytes()`: возвращают `BytesView` без копирования для записанного диапазона или экспортируют неизменяемый `Bytes`

### Скользящий буфер чтения

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: создаёт потоковый буфер чтения с постоянной ёмкостью и верхним пределом возврата памяти в режиме простоя
- `push(chunk)` / `consume(n)` / `clear()`: добавляют фрагменты, сдвигают окно потребления и при обнулении после превышения лимита сжимают буфер до постоянной ёмкости
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: возвращают информацию о непрочитанном окне, поддерживают чтение по индексу, создание представлений без копирования и извлечение байтов
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: читают целые числа без копирования в форматах big-endian и little-endian
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: без выделения памяти анализируют знаковое десятичное ASCII-целое на основе SWAR с проверкой переполнения
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: проверка ASCII без копирования, сравнение с игнорированием регистра и декодирование строки
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: ищут позиции одиночного байта, CRLF и пустых строк

### Инструменты для работы с фиксированными буферами и преобразования текстовых байтов

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: читают целые числа из `BytesView` по указанному смещению
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: прямое чтение и запись целых в формате little-endian для `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: двунаправленное преобразование байтов Latin-1 и однобайтовых JS-строк

## Оценка производительности

${ ./bench.md }

Исходный код для тестирования и скрипты построения графиков — в [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
