# buf

Núllafritunarskalanlegt bytabuffert, glíðandi streymslugerðar læsibuffert og safn fyrir lestur og skrift heilla tala í stóra- og litla-endaskipan, sem styður jafnframt Native, Wasm-GC, Wasm og JS sem markmið.

Notar `FixedArray[Byte]` sem samfellda undirliggjandi geymslu. `ByteBuf` á skrifhliðinni býður upp á innfellda skrift heilla tala og endurræslugerð á staðnum, en `ReadBuf` á leshliðinni býður upp á glíðandi glugga með áætluðum línulegum tíma og núllafritunarleit að heillum tölum, ASCII, UTF-8 og línumörkum, og fækkar og skilar minni þegar óvirkni afturvirkjun kemur fram.

## Dæmi um notkun

Innleiðið í `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Notið `ByteBuf` til að setja saman tvíundarskilaboð og endurræsa lengdina, og notið `ReadBuf` til að streymja-greina gagnapakka:

```moonbit
// Búið til skrifbuffert út frá getuvitnun og skrifið í röð kennilögun, staðgengillengd og notagögn
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Notið glíðandi læsibuffert til að lesa svið og línumörk stigvaxandi
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Skýring á viðmótum

### Skrifbuffert

- `ByteBuf(capacity?)`: Býr til skrifbuffert með valfrjálegri upphaflegri getu
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: Fyrirspurnir um fjölda skrifaðra bytea, undirliggjandi getu og `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: Endurnýjun bufferts, stilling lengdar eða fækkun þegar óvirkur
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: Viðbót einingsbyta, fastlengd fylkis, `BytesView`, UTF-8 texts og tíundarheilla tala án minnisúthlutunar
- `utf8_byte_length(text)`: Reiknar án minnisúthlutunar UTF-8-lengd sem samsvarar byteafjölda `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: Viðbót heilla tala í litla-endaskipan og endurræslugerð á staðnum
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: Viðbót heilla tala í stóra-endaskipan og endurræslugerð á staðnum
- `view()` / `to_bytes()`: Skilar núllafrituðum `BytesView` yfir skrifaða sviðið eða útflutir óbreytanlegt `Bytes`

### Glíðandi læsibuffert

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: Býr til streymslugerðar læsibuffert með varanlegri getu og hámarki fyrir minnisviðförun þegar óvirkur
- `push(chunk)` / `consume(n)` / `clear()`: Bætir við skorpum, færir neysluggluggann fram og fækkar aftur í varanlega getuna þegar neysla er stillt á núll eftir að mörk voru borin
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: Fyrirspurnir um ólesinn glugga, styður vistmunnarlestur, núllafrituð sýnishluti og útdrátt bytea
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: Núllafrituð lestur heilla tala í stóra- og litla-endaskipan
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: SWAR-undirstað nálgun án minnisúthlutunar á merktum tíundar-ASCII-heitum tölum með yfirfyllslukönnun
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: Núllafrituð ASCII-könnun, samanburður án tillits til stór- og smástafa og afkóðun stafa
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: Leit að einingsbyta, CRLF og staðsetning tómlínuskilja

### Verkfæri fyrir fasta buffert og umbreytingu á texta- og bytagögnum

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: Lesur heillar tölu við tiltekinn hliðrun í `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: Beinn lestur og skrift í litla-endaskipan fyrir `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Tvíhliða umbreyting milli Latin-1-bytea og einstakstákna JS-strengja

## Afkastamatsmælingar

${ ./bench.md }

Kóðir fyrir mælingar og teikningarskriftur má finna í [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
