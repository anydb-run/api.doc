# buf

کتێبخانەی بۆفەری بایتی بەردەست-کۆپیکراوی فراوان‌پەڕ، بۆفەری خوێندنەوەی ڕەوتی پەنجەرەجوڵاو و خوێندنەوەنووسینەوەی ژمارە تەواوەکان بە شێوازی little-endian و big-endian، کە هەروەها ئامانجەکانی Native، Wasm-GC، Wasm و JS پشتگیری دەکات.

`FixedArray[Byte]` وەک هەڵگرتنی بەردەوامی ژێرخان بەکار دەهێنرێت؛ لە لای نووسین `ByteBuf` نووسینی ناوخۆیی ژمارە تەواوەکان و پڕکردنەوەی شوێنی خۆی دابین دەکات، لە لای خوێندنەوەش `ReadBuf` پەنجەرەیەکی جوڵاو بە کاتی هێڵیی مامناوەند و گەڕان بە شێوەی بەردەست-کۆپی بۆ ژمارە تەواوەکان، ASCII، UTF-8 و دابەشکەرەکانی ڕیز دابین دەکات، هەروەها کاتێک بەکارنەهێنراو دەبێت قەبارەکەی کەم دەکاتەوە و بیرگەکە دەگەڕێنێتەوە.

## نموونەی بەکارهێنان

لە `moon.pkg` دا هێنانە ناوەوە:

```moonbit
import {
  "anydb/api/buf",
}
```

بۆ پێکهێنانی پەیامی باینری و پڕکردنەوەی درێژییەکە `ByteBuf` بەکاربهێن

```moonbit
// بەپێی ئاماژەی قەبارە، بفرێ نووسین دروست بکە، کە نیشانە، درێژی شوێنگیر و بارگا بەردوایی نووسین بکرێت
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// بە بفرێ خوێندنەوەی جوڵاو، فڵدەکان و بەشکەرە هێڵەکان بەشێوەی زیاد بخوێنەوە
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## ناسەرمای ڕووکار

### بفرێ نووسین

- `ByteBuf(capacity?)`: بەپێی قەبارەی سەرەتای ئارامەوە بفرێ نووسین دروست بکە
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: پوختەی ژمارەی بایتە نووسراوەکان، قەبارەی بنەڕەت و `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: دووبارەکاری بفر، نوێکردنەوەی درێژی یان بچووککردنەوە لە کاتی بێکاریدا
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: زیادکردنی یەک بایت، پارچەی ئەرەی بەدرێژی نەگۆڕ، `BytesView`، دەق UTF-8 و ژمارەی ڕەقمی بیستیی بێداخڵان
- `utf8_byte_length(text)`: ھەژمارکردنی درێژی UTF-8 بەبێ داخڵان کە لەگەڵ بایتەکانی `write_string_utf8` یەکسانە
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: زیادکردنی ژمارەی لایتڵ-ئێندیان و پڕکردنەوە لە شوێنی بنەڕەتی
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: زیادکردنی ژمارەی بەیگ-ئێندیان و پڕکردنەوە لە شوێنی بنەڕەتی
- `view()` / `to_bytes()`: گەڕاندنەوەی `BytesView` بێکۆپی بۆ ڕێژەی نووسراو یان ھەناردەی `Bytes` بێگۆڕ

### بفرێ خوێندنەوەی جوڵاو

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: دروستکردنی بفرێ خوێندنەوەی ڕووداوانە بە قەبارەی ڕاوای و سەنگەری ڕێگایەوەی بێکاری
- `push(chunk)` / `consume(n)` / `clear()`: زیادکردنی پارچە، پێشخستنی پەنجەرەی بەکارھێنان، و بچووککردنەوە بۆ قەبارەی ڕاوای کاتێک بەکارھێنان لەسەرەوەی سەنگەر سەفر دەبێت
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: پوختەی پەنجەرەی نەخوێندراو، پشتگیری خوێندنەوەی ژمارەیی، پەڕبڕی دیمەنی بێکۆپی و لابردنی بایت
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: خوێندنەوەی ژمارەی بەیگ-ئێندیان و لایتڵ-ئێندیان بەبێ کۆپی
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: شیکردنەوەی ژمارەی ڕەقمی بیستیی ASCII گشتی بە SWAR بەبێ داخڵان و پشکنینی پەڕدانەوە
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: پشکنینی ASCII بێکۆپی، بەراوردکردنی بێجیاوازی بەچەندیی و کێشردنەوەی زنجیرە
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: دۆزینەوەی شوێنی جیاکەری یەک بایت، CRLF و هێڵی بەتاڵ

### ئامرازەکانی بفری نەگۆڕ و گۆڕینەوەی بایتە دەقییەکان

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: خوێندنەوەی ژمارە لە شوێنی دیاریکراو لە `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: خوێندنەوە و نووسینی ڕاستەوخۆی لایتڵ-ئێندیان بۆ `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: گۆڕینەوەی دووئەلیشانی نێوان بایتەکانی Latin-1 و زنجیرەی JS یەک بایت

## پێوەری کارکردن

${ ./bench.md }

بۆ کۆدی سەرچەمەی پێوەری کارکردن و سکریپتی وێنەکێشان، سەیری [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench) بکە.
