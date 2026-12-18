# buf

Librari për tamponë të zgjerueshëm bajtësh me zero-kopjim, tamponë leximi rrjedhës me dritare rrëshqitëse dhe lexim/shkrim numrash të plotë me renditje little-endian dhe big-endian, duke mbështetur njëkohësisht objektivat Native, Wasm-GC, Wasm dhe JS.

Me `FixedArray[Byte]` si ruajtje të vazhdueshme në nivelin e ulët; në anën e shkrimit, `ByteBuf` ofron shkrim të integruar numrash të plotë dhe mbushje në vend, ndërsa në anën e leximit, `ReadBuf` ofron dritare rrëshqitëse me kohë amortizuar lineare dhe gjetje me zero-kopjim të numrave të plotë, ASCII-së, UTF-8-së dhe ndarësve të rreshtave; kur tamponi mbetet i përdorur, ai zvogëlohet dhe kthen memorien.

## Shembull përdorimi

Importoni në `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Përdorni `ByteBuf` për të përbërë mesazhe binare dhe për të mbushur gjatësinë, ndërsa përdorni `ReadBuf` për të analizuar rrjedhësisht paketat e të dhënave:

```moonbit
// Krijo tamponin e shkrimit sipas kapacitetit të sugjeruar dhe shkruaj renditshëm identifikuesin, gjatësinë e vendmbajtësit dhe ngarkesën
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Përdor tamponin e leximit me dritare rrëshqitëse për të lexuar inkrementalisht fushat dhe ndarësit e rreshtave
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Përshkrimi i ndërfaqes

### Tamponi i shkrimit

- `ByteBuf(capacity?)`: Krijon një tampon shkrimi sipas kapacitetit fillestar opsional
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: Kërkon numrin e bajteve të shkruara, kapacitetin bazë dhe `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: Ripërdor tamponin, rregullon gjatësinë ose e zvogëlon atë kur mbetet i përdorur
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: Shton një bajt, fragmente të tabeleve me gjatësi të fiksuar, `BytesView`, tekst UTF-8 dhe numra të plotë dhjetorë pa alokim
- `utf8_byte_length(text)`: Llogarit pa alokim gjatësinë UTF-8 që përputhet me bajtet e `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: Shton numra të plotë me renditje little-endian dhe i mbush në vend
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: Shton numra të plotë me renditje big-endian dhe i mbush në vend
- `view()` / `to_bytes()`: Kthen një `BytesView` me zero-kopjim të intervalit të shkruar ose eksporton një `Bytes` të pandryshueshëm

### Tamponi i leximit me dritare rrëshqitëse

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: Krijon një tampon leximi rrjedhës me kapacitet të qëndrueshëm dhe kufi të rikuperimit kur mbetet i përdorur
- `push(chunk)` / `consume(n)` / `clear()`: Shton fragmente të reja, zhvendos përpara dritaren e konsumit dhe, kur konsumi e kalon kufirin dhe del në zero, e zvogëlon tamponin duke e kthyer në kapacitetin e qëndrueshëm
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: Kërkon dritaren e palexuar, mbështet leximin me indeks, krijon pamje me zero-kopjim dhe nxjerr bajte
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: Lexon numra të plotë me renditje big-endian dhe little-endian pa kopjim
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: Analizon pa alokim numra të plotë ASCII dhjetorë me shenjë duke përdorur SWAR, me kontroll mbishkrimi
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: Verifikon ASCII-në pa kopjim, krahason duke shpërfillur shkronjat e mëdha e të vogla dhe dekodon vargje
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: Gjen pozicionet e një bajti, CRLF-së dhe rreshtave bosh

### Mjete për tamponë të fiksuar dhe shndërrimin e bajteve të tekstit

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: Lexon numra të plotë në zhvendosjen e caktuar të `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: Lexim dhe shkrim të drejtpërdrejtë me renditje little-endian për `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Shndërron në mënyrë të dyanshme midis bajteve Latin-1 dhe vargjeve JS me një bajt për karakter

## Vlerësimi i performancës

${ ./bench.md }

Kodi burimor i testimit dhe skriptet e vizatimit gjenden në [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
