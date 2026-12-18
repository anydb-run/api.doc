# buf

Нөлдік көшірулі кеңейтілетін байт буфері, сырғымалы ағындық оқу буфері және кіші/үлкен байт ретіндегі бүтін сандарды оқу-жазу кітапханасы; Native, Wasm-GC, Wasm және JS нысандарын бір мезгілде қолдайды.

Негізгі үздіксіз жад ретінде `FixedArray[Byte]` қолданылады. Жазу жағындағы `ByteBuf` бүтін сандарды инлайн жазу мен орнында кейіннен толтыру мүмкіндігін ұсынады; оқу жағындағы `ReadBuf` амортизациялық сызықтық уақытта жұмыс істейтін сырғымалы терезені, сондай-ақ бүтін сандарды, ASCII, UTF-8 және жол бөлігіштерін нөлдік көшіру арқылы іздеуді қамтамасыз етеді, ал бос күйге өткенде көлемін кішірейтіп, жадты қайтарады.

## Қолдану мысалы

`moon.pkg` ішіне енгізу:

```moonbit
import {
  "anydb/api/buf",
}
```

`ByteBuf` арқылы екілік хабарламаны құрастырып, ұзындығын кейіннен толтыру және `ReadBuf` арқылы деректер пакеттерін ағындық түрде талдау:

```moonbit
// Сыйымдылық туралы кеңес бойынша жазу буферін жасап, белгішені, орынбасар ұзындықты және жүктемені ретімен жазу
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Сырғымалы оқу буферін пайдаланып, өрістер мен жол бөлігіштерін біртіндеп оқу
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Интерфейс сипаттамасы

### Жазу буфері

- `ByteBuf(capacity?)`: міндетті емес бастапқы сыйымдылықпен жазу буферін жасайды
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: жазылған байт санын, негізгі сыйымдылықты және `FixedArray[Byte]` мәнін сұрайды
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: буферді қайта пайдалану, ұзындығын реттеу немесе бос кезде көлемін кішірейту
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: бір байтты, тұрақты ұзындықтағы массив үзіндісін, `BytesView` мәнін, UTF-8 мәтінін және жад бөлмей ондық бүтін сандарды қосу
- `utf8_byte_length(text)`: `write_string_utf8` жазатын байттарға сәйкес келетін UTF-8 ұзындығын жад бөлмей есептейді
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: кіші байт ретіндегі бүтін сандарды қосу және орнында кейіннен толтыру
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: үлкен байт ретіндегі бүтін сандарды қосу және орнында кейіннен толтыру
- `view()` / `to_bytes()`: жазылған аралықтың нөлдік көшірулі `BytesView` көрінісін қайтарады немесе өзгермейтін `Bytes` мәнін экспорттайды

### Сырғымалы оқу буфері

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: тұрақты сыйымдылығы мен бос күйде жадты қайтарудың жоғарғы шегі бар ағындық оқу буферін жасайды
- `push(chunk)` / `consume(n)` / `clear()`: фрагменттерді қосады, тұтыну терезесін алға жылжытады және шектен асқаннан кейін тұтыну нөлге түскенде көлемді тұрақты сыйымдылыққа дейін кішірейтеді
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: оқылмаған терезені сұрау, индекс арқылы оқуды қолдау, нөлдік көшірулі көрініс үзінділерін алу және байттарды шығару
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: үлкен және кіші байт ретіндегі бүтін сандарды көшірусіз оқу
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: SWAR негізінде таңбалы ондық ASCII бүтін санын жад бөлмей талдау және толып кетуді тексеру
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: ASCII мәнін нөлдік көшірумен тексеру, регистрді елемей салыстыру және жолдарды декодтау
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: жеке байттың, CRLF тізбегінің және бос жолмен бөлудің орнын іздеу

### Тұрақты буферлер және мәтін мен байттарды түрлендіру құралдары

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: `BytesView` ішінде көрсетілген ығысу орнынан бүтін сандарды оқу
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: `FixedArray[Byte]` үшін кіші байт ретінде тікелей оқу және жазу
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Latin-1 байттары мен бір байттық JS жолдарын өзара түрлендіру

## Өнімділікті бағалау

${ ./bench.md }

Бағалаудың бастапқы коды мен график салу скрипттерін [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench) бөлімінен қараңыз.
