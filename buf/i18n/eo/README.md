# buf

Libraro pri nulkopieja skalebla bajta bufero, glitanta flua lega bufero kaj legado/skribo de entjeroj en malgrand- kaj grand-endianaj formoj, samtempe subtenanta la celojn Native, Wasm-GC, Wasm kaj JS.

Kun `FixedArray[Byte]` kiel suba kontinua stokado, la skriba flanko `ByteBuf` ofertas enlinian skribadon de entjeroj kaj surlokan retroplenigon; la lega flanko `ReadBuf` ofertas glitan fenestron kun amortizita lineara tempo kaj nulkopiejan serĉadon de entjeroj, ASCII, UTF-8 kaj linifiniloj, kaj kiam senokupa ĝi malpligrandigas la buferon kaj redonas la memoron.

## Ekzemplo de uzo

Enkonduku en `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Uzadu `ByteBuf` por kunmeti binarajn mesaĝojn kaj retroplenigi iliajn longojn, kaj `ReadBuf` por flu-analizi datumpaketojn:

```moonbit
// Kreu skriban buferon laŭ la proponita kapacito kaj skribu sinsekve identigilon, plenigilan longon kaj ŝarĝon
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Uzadu glitan legan buferon por kreskeme legi kampojn kaj linifinilojn
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Interfaca priskribo

### Skriba bufero

- `ByteBuf(capacity?)`: kreas skriban buferon laŭ opcia komenca kapacito
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: kontrolas la nombron de jam skribitaj bajtoj, la suban kapaciton kaj `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: reuzas la buferon, ĝustigas la longon aŭ malpligrandigas ĝin kiam senokupa
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: aldonas unu bajton, fragmenton de fikslonga araro, `BytesView`, UTF-8-tekston kaj dekciman enteron sen alokado
- `utf8_byte_length(text)`: sen alokado kalkulas la UTF-8-longon kongruan kun tiu de `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: aldonas malgrand-endianajn entjerojn kaj retroplenigas ilin surloke
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: aldonas grand-endianajn entjerojn kaj retroplenigas ilin surloke
- `view()` / `to_bytes()`：returnas nul-kopian `BytesView` de la jam skribita intervalo aŭ eksportas neŝanĝeblan `Bytes`

### Glitanta legado-bufro

- `ReadBuf(warm_capacity?, max_idle_capacity?)`：kreas fluigan legado-bufroon kun rezida kapacito kaj suprema limo por rekuperado kiam inaktiva
- `push(chunk)` / `consume(n)` / `clear()`：aldoni fragmentojn, antaŭenigi la konsuman fenestron, kaj post superpaso, kiam la konsumo nuligiĝas, redukti al la konstanta kapacito
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`：konsulti la nelegitan fenestron, subteni indeksan legadon, senkopian vidan tranĉadon kaj eltiron de bajtoj
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`：senkopia legado de entjeroj en granda kaj malgranda endianeco
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`：senaloka analizo de signitaj dekmilaj ASCII-entjeroj bazita sur SWAR, kun superflua kontrolado
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`：senkopia ASCII-ĉekado, komparo ignoranta grandecojn de literoj kaj malkodigo de ĉenoj
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`：serĉi poziciojn de unuopa bajto, CRLF kaj malplena linio

### Iloj por fiksa bufero kaj teksta bajta konvertado

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`：legi entjerojn je donita ofseto en `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`：rekta malgranda-endiana legado kaj skribo por `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`：bidirekta konvertado inter Latin-1-bajtoj kaj unubajtaj JS-ĉenoj

## Rendimento-takso

${ ./bench.md }

Fonta kodaro por takso kaj desegnskriptoj troviĝas ĉe [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
