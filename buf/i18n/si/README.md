# buf

ශූන්‍ය-පිටපත් විස්තාරණීය බයිට් බෆර්, ස්ලයිඩින් ස්ට්‍රීම් කියවීමේ බෆර් සහ ලිට්ල්-එන්ඩියන්/බිග්-එන්ඩියන් පූර්ණ සංඛ්‍යා කියවීමේ-ලිවීමේ පොත්පතක්, Native, Wasm-GC, Wasm සහ JS ඉලක්ක සියල්ලටම සහාය දක්වයි.

`FixedArray[Byte]` යටත් පෙළගැස්වුණු ගබඩාව ලෙස භාවිත කරයි. ලිවීමේ පැත්තේ `ByteBuf` අන්තර්ගත පූර්ණ සංඛ්‍යා ලිවීම සහ ස්ථානීය පසුකාලීන කිරීම සපයයි. කියවීමේ පැත්තේ `ReadBuf` මාධ්‍යක ඉරිතාචාරීය කාලයක් ගතවන ස්ලයිඩින් වින්ඩෝවක් සහ ශූන්‍ය-පිටපත් පූර්ණ සංඛ්‍යා, ASCII, UTF-8 සහ පේළි-වෙන්කරන ලකුණු සෙවීම සපයයි. නිෂ්ක්‍රිය වූ විට ධාරිතාව කුඩා කර මතකය ආපසු දෙයි.

## භාවිත නිදර්ශන

`moon.pkg` තුළ ඇතුළත් කරන්න:

```moonbit
import {
  "anydb/api/buf",
}
```

`ByteBuf` භාවිතයෙන් ද්විමය පණිවිඩ සකසා දිග ස්ථානීයව පසුකාලීන කරන්න. `ReadBuf` භාවිතයෙන් දත්ත කට්ටල ස්ට්‍රීම් වශයෙන් විශ්ලේෂණය කරන්න:

```moonbit
// ධාරිත
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// ස්ලයිඩිං කියවීම් බෆරය භාවිතයෙන් ක්ෂේත්‍ර සහ පේළි සීමකයන් ඉන්ක්‍රිමෙන්ටාල්ව කියවීම
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## අතුරුමුහුණත් විස්තරය

### ලේඛන බෆරය

- `ByteBuf(capacity?)`：විකල්ප ආරම්භක ධාරිතාවක් අනුව ලේඛන බෆරයක් නිර්මාණය කරයි
- `length()` / `capacity()` / `is_empty()` / `raw_data()`：ලියා ඇති බයිට් සංඛ්‍යාව, යටිතල ධාරිතාව සහ `FixedArray[Byte]` පරීක්ෂා කරයි
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`：බෆරය නැවත භාවිත කිරීම, දිග සකස් කිරීම හෝ නිෂ්ක්‍රිය වූ විට සංකෝචනය කිරීම
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`：තනි බයිට්, නියත-දිග අරේ කොටස්, `BytesView`, UTF-8 පෙළ සහ ශුන්‍ය-වෙන්කර නොගන්නා දශම පූර්ණ සංඛ්‍යා එක් කිරීම
- `utf8_byte_length(text)`：`write_string_utf8` සමඟ බයිට් දිගෙන් සමාන UTF-8 දිග ශුන්‍ය-වෙන්කර නොගෙන ගණනය කරයි
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`：කුඩා-අන්ත පූර්ණ සංඛ්‍යා එක් කිරීම සහ මුල් ස්ථානයේ ප්‍රතිපූරණය කිරීම
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`：ලොකු-අන්ත පූර්ණ සංඛ්‍යා එක් කිරීම සහ මුල් ස්ථානයේ ප්‍රතිපූරණය කිරීම
- `view()` / `to_bytes()`：ලියා ඇති පරාසයෙන් ශුන්‍ය-පිටපත් `BytesView` එකක් ආපසු ලබා දීම හෝ වෙනස් නොකළ හැකි `Bytes` එකක් අපනයනය කිරීම

### ස්ලයිඩිං කියවීම් බෆරය

- `ReadBuf(warm_capacity?, max_idle_capacity?)`：නිරන්තර ධාරිතාවක් සහ නිෂ්ක්‍රිය ප්‍රතිසාධන උපරිමයක් සහිත ප්‍රවාහාත්මක කියවීම් බෆරයක් නිර්මාණය කරයි
- `push(chunk)` / `consume(n)` / `clear()`：කොටස් එක් කිරීම, පෙරට ගෙන යන පරිභෝජන ජනේලය සකස් කිරීම සහ සීමාව ඉක්මවා පරිභෝජනය ශුන්‍ය වූ විට නිරන්තර ධාරිතාවට සංකෝචනය කිරීම
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`：නොකියවා ඇති ජනේලය පරීක්ෂා කිරීම, දර්ශක මඟින් කියවීමට සහාය දැක්වීම, ශුන්‍ය-පිටපත් දර්ශන කැපීම සහ බයිට් ව්‍යුත්පාදනය කිරීම
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`：පිටපතක් නොමැති ලොකු-අන්ත සහ කුඩා-අන්ත පූර්ණ සංඛ්‍යා කියවීම
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`：SWAR මත පදනම් වූ ශුන්‍ය-වෙන්කර නොගන්නා සංකේතිත දශම ASCII පූර්ණ සංඛ්‍යා විශ්ලේෂණය සහ ඕවර්ෆ්ලෝ පරීක්ෂාව
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`：ශුන්‍ය-පිටපත් ASCII පරීක්ෂාව, අකුරු-කේස් නොසලකා සංසන්දනය සහ පෙළ විකේතනය
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`：තනි බයිට්, CRLF සහ හිස් පේළි වෙන්කරන ස්ථාන සෙවීම

### නියත බෆර සහ පෙළ-බයිට් පරිවර්තන මෙවලම්

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`：`BytesView` එකේ නියත ඉස්පිරියේ පූර්ණ සංඛ්‍යා කියවීම
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`：`FixedArray[Byte]` සඳහා කුඩා-අන්ත සෘජු කියවීම් සහ ලේඛන
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`：Latin-1 බයිට් සහ තනි-බයිට් JS පෙළ අතර ද්විමාර්ගී පරිවර්තනය

## කාර්යසාධන ඇගයීම

${ ./bench.md }

ඇගයීමේ මූලාශ්‍ර කේතය සහ රේඛාචිත්‍ර ස්ක්‍රිප්ටය [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench) හි දැක්වේ.
