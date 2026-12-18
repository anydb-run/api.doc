# buf

Knjižnica za razširljive bajtne polže z ničkratnim kopiranjem, drseče pretokovne berilne polže ter branje in pisanje celih števil v little-endian in big-endian formatu, s podporo tarčam Native, Wasm-GC, Wasm in JS.

Spodnja plast neprekinjenega shranjevanja je `FixedArray[Byte]`. Na strani pisanja `ByteBuf` omogoča vstavljeno pisanje celih števil in popravljanje vstavljenih vrednosti na mestu, na strani branja pa `ReadBuf` ponuja drseče okno z amortiziranim linearnim časom ter iskanje celih števil, ASCII, UTF-8 in znakov za razmejevanje vrstic brez kopiranja; ko prostornina pade pod prag, jo skrči in vrne pomnilnik.

## Primer uporabe

V `moon.pkg` uvozite:

```moonbit
import {
  "anydb/api/buf",
}
```

Z `ByteBuf` sestavite binarno sporočilo in vstavite dolžino, z `ReadBuf` pa pretokovno razčlenite podatkovne pakete:

```moonbit
// Ustvarite pisalni polž glede na predlagano prostornino in zaporedoma zapišite oznako, rezervirano dolžino ter podatkovno maso
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Z drsečim berilnim polžem postopoma berite polja in znake za razmejevanje vrstic
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Opis vmesnikov

### Pisalni polž

- `ByteBuf(capacity?)`: Ustvari pisalni polž z neobvezno začetno prostornino
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: Pridobi število zapisanih bajtov, spodnjo prostornino in `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: Ponovno uporabi polž, prilagodi dolžino ali ob prostem prostoru skrči prostornino
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: Doda en bajt, del polja s stalno dolžino, `BytesView`, besedilo UTF-8 in decimalno celo število brez dodatne alokacije
- `utf8_byte_length(text)`: Brez dodatne alokacije izračuna dolžino UTF-8, ki ustreza bajtom, zapisanim z `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: Dodaja celá števila little-endian in popravlja vstavljene vrednosti na mestu
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: Dodaja celá števila big-endian in popravlja vstavljene vrednosti na mestu
- `view()` / `to_bytes()`: Vrne pogled `BytesView` brez kopiranja za že zapisani obseg ali izvozi nespremenljive `Bytes`

### Drseči berilni polž

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: Ustvari pretokovni berilni polž s stalno prostornino in zgornjo mejo za vračanje prostora ob neaktivnosti
- `push(chunk)` / `consume(n)` / `clear()`: Doda dele, premakne berilno okno naprej in ob prekoračitvi ter porabi, ki pade na nič, skrči polž nazaj na stalno prostornino
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: Pridobi nebrano okno, podpira branje po indeksu, pogled brez kopiranja in izločanje bajtov
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: Bere celá števila big-endian in little-endian brez kopiranja
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: Razčleni predznakovano decimalno ASCII-jevo celo število s SWAR brez dodatne alokacije in preveri preliv
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: Preverjanje ASCII, primerjava brez upoštevanja velikosti črk in dekodiranje niza brez kopiranja
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: Poišče položaj enega bajta, CRLF-ja ali ločila prazne vrstice

### Fiksni polži in orodja za pretvorbo besedilnih bajtov

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: Bere celá števila z določenega pomika v `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: Neposredno bere in piše celá števila little-endian v `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Dvosmerna pretvorba med bajti Latin-1 in enobajtne JS-jeve nize

## Merjenje zmogljivosti

${ ./bench.md }

Izvorno kodo za meritve in skripte za risanje grafik najdete v [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
