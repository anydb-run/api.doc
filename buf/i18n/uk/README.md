# buf

Бібліотека масштабованих буферів байтів із нульовим копіюванням, ковзного потокового буфера читання та читання/запису цілих чисел у порядку little-endian і big-endian; підтримує цілі Native, Wasm-GC, Wasm і JS.

Як базове безперервне сховище використовується `FixedArray[Byte]`; на стороні запису `ByteBuf` забезпечує вбудований запис цілих чисел та повернення назад у поточну позицію, а на стороні читання `ReadBuf` — ковзне вікно з амортизованим лінійним часом та пошук цілих чисел, ASCII, UTF-8 і розділювачів рядків із нульовим копіюванням; у режимі бездіяльності буфер стискається й повертає пам'ять.

## Приклад використання

Імпортуйте в `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Використовуйте `ByteBuf` для складання бінарного повідомлення й заповнення його довжини, а `ReadBuf` — для потокового розбору пакетів даних:

```moonbit
// Створити буфер запису з підказкою про ємність і послідовно записати ідентифікатор, довжину-заповнювач і корисне навантаження
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Використовувати ковзний буфер читання для поетапного зчитування полів і розділювачів рядків
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Опис інтерфейсів

### Буфер запису

- `ByteBuf(capacity?)`: створює буфер запису з необов'язковою початковою ємністю
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: повертають кількість записаних байтів, базову ємність і `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: повторно використовують буфер, змінюють його довжину або стискають у режимі бездіяльності
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: додають один байт, фрагмент масиву фіксованої довжини, `BytesView`, текст UTF-8 і десяткове ціле число без виділення пам'яті
- `utf8_byte_length(text)`: без виділення пам'яті обчислює довжину UTF-8, ідентичну кількості байтів, записаних через `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: додавання цілих чисел у порядку little-endian і повернення назад у поточну позицію
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: додавання цілих чисел у порядку big-endian і повернення назад у поточну позицію
- `view()` / `to_bytes()`: повертають перегляд `BytesView` із нульовим копіюванням для вже записаного діапазону або експортують незмінний `Bytes`

### Ковзний буфер читання

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: створює потоковий буфер читання зі сталою ємністю та верхньою межею повернення пам'яті в режимі бездіяльності
- `push(chunk)` / `consume(n)` / `clear()`: додають нові фрагменти, зміщують вікно споживання вперед і, після перевищення межі та повного споживання, стискають буфер до сталої ємності
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: перевіряють непрочитане вікно, підтримують читання за індексом, створення переглядів із нульовим копіюванням і витягування байтів
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: читання цілих чисел у порядку big-endian і little-endian без копіювання
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: розбирання знакових десяткових ASCII-цілих чисел за допомогою SWAR без виділення пам'яті та перевірка переповнення
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: перевірка ASCII без копіювання, порівняння з ігноруванням регістру та декодування рядків
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: пошук позицій окремого байта, CRLF і порожнього рядка

### Інструменти для фіксованих буферів і перетворення текстових байтів

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: читання цілих чисел із зазначеного зсуву в `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: безпосереднє читання й запис цілих чисел у порядку little-endian для `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: двостороннє перетворення між байтами Latin-1 і однобайтовими рядками JS

## Оцінювання продуктивності

${ ./bench.md }

Джерельний код бенчмарків і скрипти для побудови графіків — див. [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
