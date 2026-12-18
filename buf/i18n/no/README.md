# buf

Utvidbar bytebuffer med nullkopiering, glidende strømlesende buffer og bibliotek for lesing og skriving av heltall i både little-endian og big-endian, med støtte for Native, Wasm-GC, Wasm og JS.

Bruker `FixedArray[Byte]` som kontinuerlig underliggende lagring. På skrive-siden tilbyr `ByteBuf` inline-skriving av heltall og tilbakefylling på plass. På lese-siden tilbyr `ReadBuf` et glidende vindu med amortisert lineær tid samt nullkopiert henting av heltall, ASCII, UTF-8 og linjeseparatorer, og reduserer bufferen og frigir minnet ved inaktivitet.

## Bruksempel

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Bruk `ByteBuf` til å sette sammen binære meldinger og fylle inn lengden, og bruk `ReadBuf` til å analysere datapakker strømsvis:

```moonbit
// Opprett en skrivebuffer med angitt kapasitetstip, og skriv deretter identifikator, plassholderlengde og last i rekkefølge
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Bruk en glidende lesebuffer til å lese felt og linjeseparatorer inkrementelt
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Grensesnittsdokumentasjon

### Skrivebuffer

- `ByteBuf(capacity?)`: Oppretter en skrivebuffer med valgfri initialkapasitet
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: Henter antall skrevne bytes, den underliggende kapasiteten og `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: Gjenbruker bufferen, justerer lengden eller reduserer den ved inaktivitet
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: Legger til én byte, et fast lengde-arrayfragment, en `BytesView`, UTF-8-tekst og et desimalt heltall uten allokeringskostnad
- `utf8_byte_length(text)`: Beregner uten allokeringskostnad UTF-8-lengden som tilsvarer antall bytes fra `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: Legger til little-endian-heltall og fyller tilbake på plass
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: Legger til big-endian-heltall og fyller tilbake på plass
- `view()` / `to_bytes()`: Returnerer en nullkopiert `BytesView` over det skrevne området, eller eksporterer en uforanderlig `Bytes`

### Glidende lesebuffer

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: Oppretter en strømlesende buffer med fast kapasitet og øvre grense for frigjøring ved inaktivitet
- `push(chunk)` / `consume(n)` / `clear()`: Legger til nye biter, flytter forbruksvinduet fremover og reduserer bufferen til den faste kapasiteten når forbruket overskrider grensen og nullstilles
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: Henter det uleste vinduet, støtter lesing ved indeks, nullkopierte visningsutsnitt og uttrekking av bytes
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: Nullkopiert lesing av big-endian- og little-endian-heltall
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: Nullallokert parsing av fortegnede desimale ASCII-heltall basert på SWAR, med overskridelseskontroll
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: Nullkopiert ASCII-validering, sammenligning uten hensyn til bokstavstor og avkoding til streng
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: Finn posisjoner for enkeltbyte, CRLF og tomme linjer

### Verktøy for faste buffere og konvertering mellom tekst og bytes

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: Leser heltall ved et angitt offset i en `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: Direkte lesing og skriving i little-endian for `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Toveis konvertering mellom Latin-1-bytes og JS-strenger med én byte per tegn

## Ytelsesmålinger

${ ./bench.md }

Kildekoden for målingene og skriptene for diagrammer finnes i [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
