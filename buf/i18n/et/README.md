# buf

Nullkopeeritav, laiendatav baidipuhver, libisev vooglugev lugemispuhver ning suur- ja väikeotsusega täisarvude lugemise-kirjutamise teek, mis toetab samaaegselt Native, Wasm-GC, Wasm ja JS sihtmärke.

Alusena kasutatakse `FixedArray[Byte]`-i pideva mäluna. Kirjutamisküljel pakub `ByteBuf` täisarvude sisselukirjutamist ja kohapealset tagasitäitmist; lugemisküljel pakub `ReadBuf` amortiseeritult lineaarse ajaga libisevat akent ning täisarvude, ASCII, UTF-8 ja reaservide nullkopeeritavat otsimist. Tühjuse korral vähendab ta mahu ja vabastab mälu.

## Kasutusnäide

Importige `moon.pkg`-st:

```moonbit
import {
  "anydb/api/buf",
}
```

Kasutage `ByteBuf`-i binaarse sõnumi koostamiseks ja pikkuse tagasitäitmiseks ning `ReadBuf`-i pakettide vooglugevaks analüüsimiseks:

```moonbit
// Looge mahunäidete põhjal kirjutamispuhver ning kirjutage järjest identaator, reservpikkus ja kasutand
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Kasutage libisevat lugemispuhvrit väljade ja reaservide järkjärguliseks lugemiseks
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Liidese kirjeldus

### Kirjutamispuhver

- `ByteBuf(capacity?)`: loob kirjutamispuhvri valikulise algmahuga
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: päringud kirjutatud baitide arvu, alusmahu ja `FixedArray[Byte]` kohta
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: puhvri taaskasutamine, pikkuse muutmine või tühjuse korral mahu vähendamine
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: ühe baidi, fikseeritud pikkusega massiivi fragmenti, `BytesView`-i, UTF-8 teksti ja nullkulu kümnekohalise täisarvu lisamine
- `utf8_byte_length(text)`: nullkulu arvutus `write_string_utf8`-i baitide arvuga kokku käiva UTF-8 pikkuse
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: väikeotsusega täisarvude lisamine ja kohapealne tagasitäitmine
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: suurotsusega täisarvude lisamine ja kohapealne tagasitäitmine
- `view()` / `to_bytes()`: tagastab kirjutatud vahemiku nullkopeeritava `BytesView`-i või eksportib muutumatu `Bytes`-i

### Libisev lugemispuhver

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: loob püsiva mahuga
- `push(chunk)` / `consume(n)` / `clear()`：liisab fragmente, nihutab tarbimisakna edasi ja pärast ülepiirilist tarbimist nulliks langemist vähendab mahtu tagasi püsivõimsusele
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`：pärib lugemata akna, toetab indeksijärgset lugemist ning nullkoopiaga vaate- ja baidilõikude väljavõtt
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`：koopiateta big-endian ja little-endian täisarvude lugemine
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`：SWAR-põhine alocatsioonita märgiga kümnesüsteemi ASCII täisarvude parseerimine ja üleujunguskontroll
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`：nullkoopiline ASCII kontroll, suurtähtedest sõltumatu võrdlus ja stringide dekodeerimine
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`：otsib ühe baidi, CRLF-i ja tühja rea eraldiste asukohti

### Fikseeritud buffert ja teksti baitide teisendamise tööriistad

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`：lugeb `BytesView`-i määratud nihke kohalt täisarve
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`：`FixedArray[Byte]` jaoks väikeendiannoloogias otse lugemine ja kirjutamine
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`：Latin-1 baitide ja ühe baidi JS stringide kahesuunaline teisendamine

## Jõudluse hindamine

${ ./bench.md }

Hindamise lähtekood ja graafikute joonistamise skriptid asuvad aadressil [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
