# buf

Zero-copy skalérbar bytebuffer, glidende streaming-læsebuffer og bibliotek til læsning og skrivning af integer i både little- og big-endian, med understøttelse af Native, Wasm-GC, Wasm og JS som målplatforme.

`FixedArray[Byte]` fungerer som sammenhængende underliggende lager. På skrive-siden tilbyder `ByteBuf` inline-skrivning af integer og genindsættelse på stedet, mens `ReadBuf` på læse-siden tilbyder et glidende vindue med amortiseret lineær tid samt zero-copy-hentning af integer, ASCII, UTF-8 og linjeafgrænsere. Ved inaktivitet skrumpes bufferten, og hukommelsen returneres.

## Eksempel på brug

Importér i `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Brug `ByteBuf` til at sammensætte en binær meddelelse og genindsætte længden, og brug `ReadBuf` til at strømparse datapakker:

```moonbit
// Opret en skrivebuffer baseret på kapacitetshint og skriv sekventielt identifikator, pladsholderlængde og payload
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Brug den glidende læsebuffer til inkrementel læsning af felter og linjeafgrænsere
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Grænsefladebeskrivelse

### Skrivebuffer

- `ByteBuf(capacity?)`: Opret en skrivebuffer med valgfri initial kapacitet
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: Hent antallet af skrevne bytes, den underliggende kapacitet samt `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: Genbrug bufferten, juster længden eller skrab den ned ved inaktivitet
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: Tilføj en enkelt byte, et fastlængdearraysnit, en `BytesView`, UTF-8-tekst samt et decimalt integer uden allokering
- `utf8_byte_length(text)`: Beregn uden allokering den UTF-8-længde, der svarer til det antal bytes, `write_string_utf8` bruger
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: Tilføj little-endian-integers og genindsæt dem på stedet
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: Tilføj big-endian-integers og genindsæt dem på stedet
- `view()` / `to_bytes()`: Returnér en zero-copy `BytesView` over det skrevne område eller eksportér en uændringsbar `Bytes`

### Glidende læsebuffer

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: Opret en streaming-læsebuffer med permanent kapacitet og en øvre grænse for genindvinding ved inaktivitet
- `push(chunk)` / `consume(n)` / `clear()`: Tilføj en ny del, flyt forbrugsvinduet fremad, og skrab bufferten ned til den permanente kapacitet, når grænsen overskrides og forbruget nulstilles
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: Hent det ulæste vindue, understøt læsning via indeks, zero-copy viewsnit og byteekstraktion
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: Læs big-endian- og little-endian-integers uden kopiering
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: Pars et fortegnet decimalt ASCII-integer uden allokering ved hjælp af SWAR med overskridelseskontrol
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: Zero-copy ASCII-validering, sammenligning uden hensyn til skiftstreg og afkodning til streng
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: Find positioner for en enkelt byte, CRLF og tomme linjeforbindelser

### Værktøjer til faste buffere og konvertering mellem tekst og bytes

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: Læs et integer ved et angivet offset i en `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: Direkte little-endian-læsning og -skrivning til og fra `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Gensidig konvertering mellem Latin-1-bytes og JS-strenge med en byte pr. tegn

## Ydeevneevaluering

${ ./bench.md }

Se [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench) for evalueringskildekode og skript til diagrammer.
