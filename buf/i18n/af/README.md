# buf

’n Skalabele zero-copy-bajter vir bytes, ’n glyende stroomleesbajfer en ’n biblioteek vir die lees en skryf van klein- en groot-einde-hele getalle, wat Native, Wasm-GC, Wasm en JS as teikens ondersteun.

Dit gebruik `FixedArray[Byte]` as die onderliggende aaneenhangende berging. Die skryfsyde se `ByteBuf` bied ingeboude skryf van hele getalle en terugvul op plek, terwyl die leessyde se `ReadBuf` ’n glyende venster met gemiddelde lineêre tyd bied, asook zero-copy-herkenning van hele getalle, ASCII, UTF-8 en reëlafsluiters. Wanneer die bajfer onaktief is, word die geheue ook teruggegee deur die kapasiteit te verklein.

## Gebruiksvoorbeeld

Voer in in `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Gebruik `ByteBuf` om binêre boodskappe saam te stel en die lengte terug te vul, en gebruik `ReadBuf` om datapakette stroomgewys te ontleed:

```moonbit
// Skep ’n skryfbajfer volgens die aangeduide kapasiteit en skryf agtereenvolgens die identifikator, die lengte van die plekhouer en die lading
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Gebruik die glyende leesbajfer om velde en reëlafsluiters inkrementeel te lees
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Oorsig van die koppelvlak

### Skryfbajfer

- `ByteBuf(capacity?)`: Skep ’n skryfbajfer met ’n opsionele aanvanklike kapasiteit
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: Vra die aantal geskrewe bajters, die onderliggende kapasiteit en die `FixedArray[Byte]` op
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: Hergebruik die bajfer, pas die lengte aan of verklein dit wanneer dit onaktief is
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: Voeg een bajt, ’n vaste-lengte-arrangementfragment, ’n `BytesView`, UTF-8-teks en ’n tiendelige hele getal sonder toewysing by
- `utf8_byte_length(text)`: Bereken sonder toewysing die UTF-8-lengte wat met `write_string_utf8` se bajtaantal ooreenstem
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`：klein-einde-intiere byvoeging en in-plaas-opvulling
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`：groot-einde-intiere byvoeging en in-plaas-opvulling
- `view()` / `to_bytes()`：gee 'n nul-kopie-`BytesView` van die reeds geskrewe interval terug of eksporteer 'n onveranderlike `Bytes`

### Gly-leesbuffer

- `ReadBuf(warm_capacity?, max_idle_capacity?)`：skep 'n stroomleesbuffer met 'n permanente kapasiteit en 'n maksimum onaktiewe-ruimte-herwinningslimiet
- `push(chunk)` / `consume(n)` / `clear()`：voeg fragmente by, skuif die verbruikvenster vorentoe en skrap die kapasiteit terug na die permanente vlak wanneer die limiet oorskry is en die verbruik op nul uitloop
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`：vra die ongeleesde venster op, ondersteun indeksgebaseerde lees, nul-kopie-uitsig-sny en byte-uitgawe
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`：nul-kopie-lees van groot-einde- en klein-einde-intiere
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`：SWAR-gebaseerde nul-toewysing-ontsifering van ongeteikende desimale ASCII-intiere met oorloopvalidering
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`：nul-kopie-ASCII-toetse, groot-/kleinkas-ongesensitiewe vergelyking en tekenreeks-ontsleuteling
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`：soek na enkel-byte-, CRLF- en leë-ry-afskuwingsposisies

### Hulpmiddels vir vaste buffers en teks-na-byte-omskakeling

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`：lees intiere by die aangeduide verskuiwing in `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`：direkte klein-einde-lees en -skryf vir `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`：tweerigting-omskakeling tussen Latin-1-byte en enkelpunt-JS-tekenreekse

## Prestasie-evaluering

${ ./bench.md }

Die toets-bronkode en teken-skrips is beskikbaar by [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
