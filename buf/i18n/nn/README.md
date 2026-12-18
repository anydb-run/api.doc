# buf

Bibliotek for skalerbare bytebuffrar med nullkopiering, glidande strøymlesing og lesing/skriving av heiltal med både liten og stor endeordning, med støtte for Native, Wasm-GC, Wasm og JS.

Brukar `FixedArray[Byte]` som kontinuerleg underliggjande lagring. På skrive sida tilbyr `ByteBuf` inline-skriving av heiltal og tilbakefylling på staden, medan `ReadBuf` på lesesida tilbyr glidande vindauge med amortisert lineær tid og nullkopiert henting av heiltal, ASCII, UTF-8 og radavgrensarar. Ved inaktivitet krympar han òg og frigjev minnet.

## Brukardøme

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Bruk `ByteBuf` til å setje saman binære meldingar og oppdatere lengda, og `ReadBuf` til å parsete datapakkar strøymvis:

```moonbit
// Opprett ein skrivebuffert basert på kapasitetsforslaget, og skriv deretter identifikator, plasshaldarlengd og last i rekkjefølgje
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Bruk ein glidande lesebuffert til å lese felt og radavgrensarar inkrementelt
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Grensesnittskildring

### Skrivebuffert

- `ByteBuf(capacity?)`: Opprett ein skrivebuffert med valfri startkapasitet
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: Spør etter talet på skrivne byte, den underliggjande kapasiteten og `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: Gjenbruk bufferten, endre lengda eller krymp han ved inaktivitet
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: Legg til éin byte, eit fast lengdearray, ein `BytesView`, UTF-8-tekst og eit desimalt heiltal utan allokering
- `utf8_byte_length(text)`: Reknar utan allokering ut UTF-8-lengda som svarar til talet på byte frå `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: Legg til heiltal med liten endeordning og fyll tilbake på staden
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: Legg til heiltal med stor endeordning og fyll tilbake på staden
- `view()` / `to_bytes()`: Returnerer ein nullkopiert `BytesView` over det skrivne området eller eksporterer ein uforanderleg `Bytes`

### Glidande lesebuffert

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: Opprett ein strøymlesebuffert med fast kapasitet og ein øvre grense for frigjeving ved inaktivitet
- `push(chunk)` / `consume(n)` / `clear()`: Legg til nye delar, flytt forbruksvindauget framover, og krymp tilbake til den faste kapasiteten når forbruket går over grensa og blir nullstilt
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: Spør etter det ulesne vindauget, støtt lesing med indeks, nullkopierte visningssnitt og uttrekking av byte
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: Les heiltal med stor og liten endeordning utan kopiering
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: Tolkar eit teikna desimalt ASCII-heiltal utan allokering ved hjelp av SWAR, med overskridingskontroll
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: Kontroller ASCII utan kopiering, samanlikn utan omsyn til stor og liten bokstav og dekode tekstar
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: Finn posisjonar for éin byte, CRLF og tomme rekkjer

### Verktøy for faste buffrar og konvertering mellom tekst og byte

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: Les heiltal frå ein gjeven forskyving i ein `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: Direkte lesing og skriving med liten endeordning for `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Konverter Latin-1-byte og JS-stringar med éin byte per teikn begge vegar

## Prestasjonsmåling

${ ./bench.md }

Testkode og skript for diagram finst i [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
