# buf

نۆل كۆچۈرمە ئېلىپ كېڭەيتىلەلەيدىغان بايت بوفېرى، سۈرۈلۈپ ئوقۇش ئېقىملىق بوفېرى ۋە چوڭ-كىچىك تەرەپلىك پۈتۈن سان ئوقۇش-يېزىش كۇتۇپخانىسى؛ Native، Wasm-GC، Wasm ۋە JS نىشانلىرىنى ھەممىسىنى قوللايدۇ.

ئاساسىي قاتلامدا `FixedArray[Byte]` نى داۋاملىق ساقلىغۇچ قىلىپ ئىشلىتىدۇ؛ يېزىش تەرەپتىكى `ByteBuf` بىر قاتلاملىق پۈتۈن سان يېزىش ۋە ئورنىدا تولدۇرۇش ئىقتىدارىنى تەمىنلەيدۇ؛ ئوقۇش تەرەپتىكى `ReadBuf` بولسا ئوتتۇرىچە سىزىقلىق ۋاقىتتا سۈرۈلۈپ ئىشلەيدىغان كۆزنەك، نۆل كۆچۈرمە پۈتۈن سان، ASCII، UTF-8 ۋە سەت ئايرىغۇچ ئىزدەش ئىقتىدارىنى تەمىنلەيدۇ، بوش قالغاندا سىغىمنى كىچىكلەتىپ ئىچكى ساقلىغۇچنى قايتۇرىدۇ.

## ئىشلىتىش مىسالى

`moon.pkg` ئىچىگە كىرگۈزۈڭ:

```moonbit
import {
  "anydb/api/buf",
}
```

`ByteBuf` ئارقىلىق ئىككىلىك خەۋەرنى قۇراشتۇرۇپ ئۇزۇنلۇقىنى ئورنىدا تولدۇرۇڭ، `ReadBuf` ئارقىلىق سانلىق مەلۇمات بۆلەكلىرىنى ئېقىم شەكلىدە تەھلىل قىلىڭ:

```moonbit
// سىغىم كۆرسەتمىسى بويىچە يېزىش بوفېرى يارىتىدۇ، بەلگە، ئورۇن ئالىدۇ ئۇزۇنلۇق ۋە يۈكنى تەرتىپ بويىچە يازىدۇ
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// سۈرۈلۈپ ئوقۇش بوفېرى ئارقىلىق مەيدانلار ۋە سەت ئايرىغۇچلارنى قوشۇپ ئوقۇيدۇ
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## ئارايۈز چۈشەندۈرۈشى

### يېزىش بوفېرى

- `ByteBuf(capacity?)`: تاللانما دەسلەپكى سىغىم بويىچە يېزىش بوفېرى يارىتىدۇ
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: يېزىلغان بايت سانى، ئاساسىي سىغىم ۋە `FixedArray[Byte]` نى سۈرۈشتۈرىدۇ
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: بوفېرنى قايتا ئىشلىتىش، ئۇزۇنلۇقنى تەڭشەش ياكى بوش قالغاندا سىغىمنى كىچىكلەشتۈرۈش
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: بىر بايت، مۇقىم ئۇزۇنلۇقتىكى تىزىملىك پارچىسى، `BytesView`، UTF-8 تېكىستى ۋە نۆل تەقسىملەش ئونلۇق پۈتۈن سان قوشۇپ يازىدۇ
- `utf8_byte_length(text)`: نۆل تەقسىملەش بىلەن `write_string_utf8` گە ماس كېلىدىغان UTF-8 ئۇزۇنلۇقىنى ھېسابلايدۇ
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: كىچىك تەرەپلىك پۈتۈن سانلارنى قوشۇپ يېزىش ۋە ئورنىدا تولدۇرۇش
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: چوڭ تەرەپلىك پۈتۈن سانلارنى قوشۇپ يېزىش ۋە ئورنىدا تولدۇرۇش
- `view()` / `to_bytes()`: يېزىلغان ئارالىقنىڭ نۆل كۆچۈرمە `BytesView` سىنى قايتۇرىدۇ ياكى ئۆزگەرتىلمەيدىغان `Bytes` نى چىقىرىدۇ

### سۈرۈلۈپ ئوقۇش بوفېرى

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: داۋاملىق ساقلىنىدىغان سىغىم ۋە بوش قالغاندا قايتۇرۇش چەكى بار ئېقىملىق ئوقۇش بوفېرى يارىتىدۇ
- `push(chunk)` / `consume(n)` / `clear()`: پارچىلارنى قوشۇپ كىرگۈزۈش، ئىستېمال كۆزنىكىنى ئالدىغا سىيرىش ۋە چەكتىن ئېشىپ ئىستېمال نۆلگە چۈشكەندە داۋاملىق سىغىمغا قايتۇرۇپ سىغىمنى كىچىكلەشتۈرۈش
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: ئوقۇلمىغان كۆزنىكنى سۈرۈشتۈرۈش، كۆرسەتكۈچ بويىچە ئوقۇش، نۆل كۆچۈرمە كۆرۈنۈش پارچىلاش ۋە بايت چىقىرىشنى قوللايدۇ
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: كۆچۈرمەي چوڭ ۋە كىچىك تەرەپلىك پۈتۈن سانلارنى ئوقۇش
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: SWAR ئاساسىدا نۆل تەقسىملەش ئىشارەتلىك ئونلۇق ASCII پۈتۈن سانىنى ئايرىش ۋە ئېشىپ چىقىشنى تەكشۈرۈش
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: نۆل كۆچۈرمە ASCII تەكشۈرۈش، چوڭ-كىچىك ھەرپنى نەزەرگە ئالماي سېلىشتۇرۇش ۋە تېكىستنى ئايرىش
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: بىر بايت، CRLF ۋە بوش سەت ئايرىغۇچ ئورنىنى ئىزدەش

### مۇقىم بوفېر ۋە تېكىست-بايت ئالماشتۇرۇش قوراللىرى

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: `BytesView` دىكى بەلگىلەنگەن يۆتكىلىش ئورنىدىكى پۈتۈن سانلارنى ئوقۇش
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: `FixedArray[Byte]` غا يۆنىلگەن كىچىك تەرەپلىك بىۋاسىتە ئوقۇش-يېزىش
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Latin-1 بايتى بىلەن بىر بايتلىق JS تېكىستىنى ئۆزئارا ئالماشتۇرۇش

## ئىقتىدار باھالاش

${ ./bench.md }

باھالاش مەنبە كودى ۋە سۈرەت سىزىش پروگراممىلىرىنى [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench) دىن كۆرۈڭ.
