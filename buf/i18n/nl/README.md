# buf

Schaalbare zero-copy bytebuffer, sliding stream-readbuffer en bibliotheek voor het lezen en schrijven van big-endian- en little-endian-integer, met ondersteuning voor Native, Wasm-GC, Wasm en JS als doelen.

Gebruikt `FixedArray[Byte]` als onderliggende aaneengesloten opslag. Aan de schrijfzijde biedt `ByteBuf` inline integerschrijving en terugschrijven op locatie; aan de leeszijde biedt `ReadBuf` sliding windows met amortised lineaire tijd en zero-copy ophalen van integers, ASCII, UTF-8 en regelafscheiders, en verkleint de buffer bij inactiviteit om geheugen vrij te geven.

## Gebruiksvoorbeeld

Importeren in `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Gebruik `ByteBuf` om binaire berichten samen te stellen en de lengte in te vullen, en `ReadBuf` om datapakketten stroomsgewijs te parsen:

```moonbit
// Maak een schrijfbuffer op basis van een capaciteitshint en schrijf achtereenvolgens een identificatie, een placeholderlengte en de payload
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Gebruik de sliding readbuffer om velden en regelafscheiders incrementeel te lezen
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Interfacebeschrijving

### Schrijfbuffer

- `ByteBuf(capacity?)`: maakt een schrijfbuffer met een optionele initiële capaciteit
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: opvragen van het aantal geschreven bytes, de onderliggende capaciteit en de `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: buffer hergebruiken, lengte aanpassen of bij inactiviteit verkleinen
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: een byte, een vastelengte-arrayfragment, een `BytesView`, UTF-8-tekst of een decimale integer zonder allocatie toevoegen
- `utf8_byte_length(text)`: de UTF-8-lengte berekenen die overeenkomt met de bytes van `write_string_utf8`, zonder allocatie
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: little-endian integers toevoegen en op locatie terugschrijven
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: big-endian integers toevoegen en op locatie terugschrijven
- `view()` / `to_bytes()`: een zero-copy `BytesView` van het geschreven bereik teruggeven of een onmutabele `Bytes` exporteren

### Sliding readbuffer

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: een stream-readbuffer aanmaken met een warmecapaciteit en een bovengrens voor herwinning bij inactiviteit
- `push(chunk)` / `consume(n)` / `clear()`: een chunk toevoegen, het consumptievenster vooruitschuiven en bij nulconsumptie na het overschrijden van de limiet terugverkleinen naar de warmecapaciteit
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: het ongelezen venster opvragen, indexlezen ondersteunen, zero-copy viewslices maken en bytes extraheren
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: big-endian- en little-endian-integers lezen zonder kopie
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: een getekende decimale ASCII-integer parseren op basis van SWAR zonder allocatie, met overflow-validatie
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: zero-copy ASCII-controle, hoofdletterongevoelige vergelijking en stringdecodering
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: de positie vinden van een enkele byte, CRLF of een lege-regel-afscheider

### Hulpmiddelen voor vaste buffers en tekstbyteconversie

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: leest een geheel getal op de opgegeven offset in `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: directe little-endian lees- en schrijfoperaties voor `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: tweerichtingsconversie tussen Latin-1-bytes en enkele-byte JS-strings

## Prestatiebenchmark

${ ./bench.md }

Zie voor de broncode van de benchmarks en de teken-scripts [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
