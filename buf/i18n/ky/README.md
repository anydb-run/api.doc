# buf

Нөл көчүрүүгө негизделген кеңейтиле турган байттык буфер, жылышма агымдык окуу буфери жана чоң/кичи эндирүүлүү бүтүн сандарды окуу-жазуу китепканасы; Native, Wasm-GC, Wasm жана JS максаттарынын баарын колдойт.

`FixedArray[Byte]` негизги үзгүлтүксүз сактагыч катары колдонулат. Жазуу тарабындагы `ByteBuf` инлайндук бүтүн сан жазууну жана ошол жеринен толтурууну камсыздайт; окуу тарабындагы `ReadBuf` орточо сызыктуу убакытта иштеген жылышма терезени, ошондой эле нөл көчүрүү менен бүтүн сандарды, ASCII, UTF-8 жана сап бөлгүчтөрдү издөөнү камсыздайт. Бош калганда ал эстутумду кыскартып, аны кайтарып берет.

## Колдонуу мисалы

`moon.pkg` файлына киргизиңиз:

```moonbit
import {
  "anydb/api/buf",
}
```

`ByteBuf` аркылуу бинардык билдирүүнү түзүп, узундугун артка толтуруңуз; `ReadBuf` аркылуу маалымат пакетин агымдык режимде талдаңыз:

```moonbit
// Ылайыктуу сыйымдуулук менен жазуу буферин түзүп, белгичени, орун ээлеп турган узундукту жана жүктү ирет менен жазуу
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Жылышма окуу буфери аркылуу талааларды жана сап бөлгүчтөрдү кадам-кадам окуу
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Интерфейстердин түшүндүрмөсү

### Жазуу буфери

- `ByteBuf(capacity?)`: тандоо боюнча баштапкы сыйымдуулук менен жазуу буферин түзөт
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: жазылган байттардын санын, негизги сыйымдуулукту жана `FixedArray[Byte]` маалыматын текшерет
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: буферди кайра колдонууга, узундугун өзгөртүүгө же бош калганда кыскартууга мүмкүндүк берет
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: бир байтты, туруктуу узундуктагы массивтин үзүндүсүн, `BytesView` объектисин, UTF-8 текстин жана эч нерсе бөлүп албастан ондук бүтүн санды кошот
- `utf8_byte_length(text)`: `write_string_utf8` менен жазылган тексттин байттык узундугун эч нерсе бөлүп албастан эсептейт
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: кичи эндирүүлүү бүтүн сандарды кошуу жана ошол жеринен толтуруу
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: чоң эндирүүлүү бүтүн сандарды кошуу жана ошол жеринен толтуруу
- `view()` / `to_bytes()`: жазылган аймактын нөл көчүрүүдөгү `BytesView` маалыматын кайтарат же өзгөртүлбөгөн `Bytes` маалыматын чыгарат

### Жылышма окуу буфери

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: туруктуу сыйымдуулугу жана бош калганда кайтаруунун жогорку чеги бар агымдык окуу буферин түзөт
- `push(chunk)` / `consume(n)` / `clear()`: жаңы үзүндүлөрдү кошот, керектелген терезени алдыга жылытат жана чектен ашканда керектөөнү нөлгө келтирип, сыйымдуулукту туруктуу деңгээлге чейин кыскартат
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: окула элек терезенин көлөмүн текшерет, индекстүү окууну, нөл көчүрүүдөгү көрүнүштүк үзүндүлөрдү жана байттарды чыгарууну колдойт
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: эч кандай көчүрүүсүз чоң жана кичи эндирүүлүү бүтүн сандарды окуу
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: SWAR негизинде эч нерсе бөлүп албастан белгилүү ондук ASCII бүтүн санын талдоо жана ашып кетүүнү текшерүү
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: нөл көчүрүү менен ASCII текшерүүсүн, баш тамгаларды эске албаган салыштырууну жана текстти декоддоону камсыздайт
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: бир байтты, CRLF жана бош сап бөлгүчтөрүнүн орундарын издейт

### Туруктуу буферлер жана текст менен байттарды өзгөртүү куралдары

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: `BytesView` объектисиндеги белгиленген офсеттен бүтүн сандарды окуйт
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: `FixedArray[Byte]` үчүн кичи эндирүүлүү түздөн-түз окуу-жазуу
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Latin-1 байттары менен бир байттуу JS саптарын өз ара өзгөртөт

## Өндүрүмдүүлүктү баалоо

${ ./bench.md }

Баалоонун булак коду жана график тартуу скрипттери [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench) бөлүмүндө жайгашкан.
