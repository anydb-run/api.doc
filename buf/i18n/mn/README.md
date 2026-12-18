# buf

Тэг хуулалтгүй, өргөтгөх боломжтой байтын буфер, шилжмэл урсгал уншилтын буфер болон их/бага эгнээтэй бүхэл тооны уншилт/бичилтийн сан бөгөөд Native, Wasm-GC, Wasm болон JS зорилтуудыг нэгэн зэрэг дэмжинэ。

`FixedArray[Byte]`-ийг доод түвшний тасралтгүй хадгалалт болгон ашигладаг. Бичилтийн талын `ByteBuf` нь бүхэл тоог шууд бичих болон эх байранд нь буцаан бөглөх боломж олгодог, уншилтын талын `ReadBuf` нь дундаж шугаман хугацаатай шилжмэл цонх, тэг хуулалтгүй бүхэл тоо, ASCII, UTF-8 болон мөрний заагчийг хайх боломжийг олгож, завсарлага үүсэхэд хэмжээгээ багасгаж санах ойн хэсгийг буцаан өгдөг。

## Хэрэглээний жишээ

`moon.pkg`-д дараах байдлаар оруулна:

```moonbit
import {
  "anydb/api/buf",
}
```

`ByteBuf`-ийг ашиглан хоёртын мессежийг угсарч уртыг нь буцаан бөглөнө, `ReadBuf`-ийг ашиглан өгөгдлийн багцыг урсгал байдлаар задлан шинжилнэ:

```moonbit
// Хэмжээний санал ёсоор бичилтийн буфер үүсгэж, таних тэмдэг, орон тооны урт болон ачааллыг дарааллаар бичнэ
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Шилжмэл уншилтын буфер ашиглан талбарууд болон мөрний заагчдыг нэмэгдэн уншина
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Интерфейсийн тайлбар

### Бичилтийн буфер

- `ByteBuf(capacity?)`: Сонголтын анхны хэмжээгээр бичилтийн буфер үүсгэнэ
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: Бичсэн байтын тоо, доод түвшний хэмжээ болон `FixedArray[Byte]`-ийг шалгана
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: Буферыг дахин ашиглах, уртыг тохируулах эсвэл завсарлага үүсэхэд хэмжээг багасгах
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: Нэг байт, тогтмол урттай массивын хэсэг, `BytesView`, UTF-8 текст болон тэг хуулалтгүй арван настай бүхэл тоог нэмж бичнэ
- `utf8_byte_length(text)`: `write_string_utf8`-тай адил байтын урттай UTF-8-ын уртыг тэг хуулалтгүй тооцно
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: Бага эгнээтэй бүхэл тоог нэмж бичих болон эх байранд нь буцаан бөглөх
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: Их эгнээтэй бүхэл тоог нэмж бичих болон эх байранд нь буцаан бөглөх
- `view()` / `to_bytes()`: Бичсэн мужийн тэг хуулалтгүй `BytesView`-ийг буцаах эсвэл өөрчлөгдөшгүй `Bytes` болгон гаргана

### Шилжмэл уншилтын буфер

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: Байнгын хэмжээ болон завсарлага үүсэхэд буцаан авах дээд хязгаартай урсгал уншилтын буфер үүсгэнэ
- `push(chunk)` / `consume(n)` / `clear()`: Хэсэг нэмж оруулах, хэрэглэсэн цонхыг урагш шилжүүлэх бөгөөд хэмжээнээс хэтэрсэн үед хэрэглэсэн хэмжээг тэг болгож байнгын хэмжээнд буцаан багасгана
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: Уншигдаагүй цонхыг шалгах, индексээр унших, тэг хуулалтгүй үзүүлэлтийн хэсэг авах болон байт гарган авах боломж олгоно
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: Хуулалтгүй их болон бага эгнээтэй бүхэл тоог унших
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: SWAR-д суурилсан тэг хуулалтгүй тэмдэглэгээтэй арван настай ASCII бүхэл тоог задлах болон хэтэрсэн эсэхийг шалгах
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: Тэг хуулалтгүй ASCII шалгалт, тохируулга үл хамаарах харьцуулалт болон текст код тайлалт
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`：Нэг байт, CRLF, хоосон мөр тусгаарлагчийн байрлалыг хайна

### Тогтмол буфер ба текстийн байт хөрвүүлэх хэрэгслүүд

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`：`BytesView`-ийн заасан шилжилтийн байрлалаас бүхэл тоог уншина
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`：`FixedArray[Byte]`-д зориулсан бага эрэмбийн шууд уншилт, бичилт
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`：Latin-1 байт ба нэг байтын JS тэмдэгт мөр хоорондын хоёр талын хөрвүүлэлт

## Гүйцэтгэлийн үнэлгээ

${ ./bench.md }

Үнэлгээний эх код болон график зуралтын скриптүүд [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench) хаягаар харагдана.
