# buf

Нол-кўчиришга асосланган кенгайтириладиган байт буфери, сирпаниб оқимли ўқиш буфери ҳамда кичик ва катта эндианликдаги бутун сонларни ўқиш-ёзиш кутубхонаси; Native, Wasm-GC, Wasm ва JS мақсадларини бир вақтнинг ўзида қўллаб-қувватлайди.

Пастки қатламда узлуксиз сақлаш учун `FixedArray[Byte]` ишлатилади. Ёзиш томонидаги `ByteBuf` ички бутун сонларни ёзиш ва ўрнида қайта тўлдиришни таъминлайди; ўқиш томонидаги `ReadBuf` эса ўртача чизиқли вақтда ишлайдиган сирпаниб оладиган ойнава, нол-кўчириш усулида бутун сонлар, ASCII, UTF-8 ва қатор ажратгичларини излаб топишни беради, шунингдек бўш вақтда кенгайликни қисқартириб хотирани қайтаради.

## Foydalanish misoli

`moon.pkg` ga kiritish:

```moonbit
import {
  "anydb/api/buf",
}
```

`ByteBuf` yordamida ikkilik xabarni tuzib, uning uzunligini joyida to‘ldiring; `ReadBuf` yordamida paket ma’lumotlarini oqimli tarzda tahlil qiling:

```moonbit
// Кенгайлик таклифига кўра ёзиш буферини яратади, танлаш белгисини, жой эгалловчи узунликни ва юкни ketma-ket ёзади
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Сирпаниб оладиган ўқиш буферидан фойдаланиб, майдонларни ва қатор ажратгичларини босқичма-босқич ўқийди
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Interfeyslar tavsifi

### Yozish buferi

- `ByteBuf(capacity?)`: ixtiyoriy boshlang'ich sig'im bo'yicha yozish buferini yaratadi
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: yozilgan baytlar sonini, asosiy sig'imi va `FixedArray[Byte]` ni so'rab olish
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: buferni qayta ishlatish, uzunlikni moslashtirish yoki bo'sh vaqtda sig'imga doimiy darajaga qisqartirish
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: yakka bayt, aniq uzunlikdagi massiv fragmenti, `BytesView`, UTF-8 matn va ajratmas o'nlik butun sonni qo'shish
- `utf8_byte_length(text)`: `write_string_utf8` ga mos baytlar soni bo'yicha ajratmas UTF-8 uzunligini hisoblash
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: kichik tug'un butun sonlarni qo'shish va o'z joyida to'ldirish
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: katta tug'un butun sonlarni qo'shish va o'z joyida to'ldirish
- `view()` / `to_bytes()`: yozilgan oraliq uchun kopyasiz `BytesView` ni qaytaradi yoki o'zgarmas `Bytes` ni eksport qiladi

### Slaydvik o'qish buferi

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: doimiy sig'im va bo'sh vaqtda qayta tiklash chegarasi bo'lgan oqimli o'qish buferini yaratadi
- `push(chunk)` / `consume(n)` / `clear()`: fragmentlarni qo'shish, iste'mol oynasini oldga surish va chegaradan oshib iste'mol nolga tushganda sig'imga doimiy darajaga qisqartirish
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: o'qilmagan oynani so'rash, indeks bo'yicha o'qish, kopyasiz vizual to'rtlash va baytlarni ajratib olish
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: kopyasiz katta va kichik tug'un butun sonlarni o'qish
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: SWAR asosidagi ajratmas ishorali o'nlik ASCII butun sonlarini tahlil qilish va overflow tekshiruvi
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: kopyasiz ASCII tekshiruvi, katta-kichik harflar farqini e'tiborga olmasdan solishtirish va matn dekodi
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: yakka bayt, CRLF va bo'sh qator ajratuvchilari pozitsiyasini izlash

### Berilgan bufer va matn baytlarini konversiya qilish asboblari

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: `BytesView` ning belgilangan siljitish nuqtasidagi butun sonlarni o'qish
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: `FixedArray[Byte]` uchun kichik tug'un to'g'ridan-to'g'ri yozish va o'qish
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Latin-1 baytlar va yakka baytli JS matnlari o'rtasida ikki tomonlama konversiya

## Unumdorlik baholashi

${ ./bench.md }

Baholash manba kodi va chizma skriptlarini [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench) da ko'ring.
