# buf

Bezkopēšanas mērogojama baitu bufera, slīdošā straumes lasīšanas bufera un mazā/galā gala kārtas veselo skaitļu lasīšanas un rakstīšanas bibliotēka, kas vienlaikus atbalsta Native, Wasm-GC, Wasm un JS mērķus.

Izmanto `FixedArray[Byte]` kā zemākā līmeņa nepārtrauktu glabātuvi. Rakstīšanas puses `ByteBuf` nodrošina veselo skaitļu ierakstīšanu tiešraidē un aizpildīšanu vietā, savukārt lasīšanas puses `ReadBuf` nodrošina slīdošu logu ar amortizētu lineāro laiku un bezkopēšanas veselo skaitļu, ASCII, UTF-8 un rindu robežzīmju atrašanu, kā arī neaktivitātes laikā samazina izmēru un atdod atmiņu.

## Lietošanas piemērs

Pievienojiet `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Izmantojiet `ByteBuf`, lai saliktu bināro ziņojumu un aizpildītu tā garumu, un `ReadBuf`, lai straumju veidā parsētu datu pakotnes:

```moonbit
// Izveidojiet rakstīšanas buferi pēc ietilpības norādes, secīgi rakstot identifikatoru, rezervēto garumu un lietderīgos datus
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Izmantojiet slīdošo lasīšanas buferi, lai pakāpeniski lasītu laukus un rindu robežzīmes
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Saskarnes apraksts

### Rakstīšanas buferis

- `ByteBuf(capacity?)`: izveido rakstīšanas buferi ar opcionālu sākuma ietilpību
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: pārbauda pierakstīto baitu skaitu, zemākā līmeņa ietilpību un `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: atkārtoti izmanto buferi, maina tā garumu vai neaktivitātes laikā samazina izmēru
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: pievieno vienu baitu, fiksēta garuma masīva fragmentu, `BytesView`, UTF-8 tekstu un desmitnieka veselu skaitli bez papildu atmiņas piesaistes
- `utf8_byte_length(text)`: bez piešķiruma aprēķina UTF-8 garumu, kas atbilst `write_string_utf8` baišu skaitam
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: mazā gala veselo skaitļu pievienošana un aizpildīšana uz vietas
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: lielā gala veselo skaitļu pievienošana un aizpildīšana uz vietas
- `view()` / `to_bytes()`: atgriež bez kopēšanas `BytesView` jau ierakstītajam intervālam vai eksportē nemainīgu `Bytes`

### Slīdošais lasīšanas buferis

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: izveido strīmīgu lasīšanas buferi ar pastāvīgo kapacitāti un brīvajām vietām atbrīvošanas limitu
- `push(chunk)` / `consume(n)` / `clear()`: pievieno šķeldas, pārvieto patēriņa logu un, kad patēriņš sasniedz nulli pēc ierobežojuma pārsniegšanas, sašaurina atpakaļ uz pastāvīgo kapacitāti
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: nolasītā loga vaļas, indeksošanas lasīšana, bez kopēšanas skata šķēles un baišu ekstrakcija
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: bez kopēšanas lielā un mazā gala veselo skaitļu lasīšana
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: SWAR balstīta bez piešķiruma zīmētā decimālā ASCII veselo skaitļu parsēšana ar pārpilna pārbaudi
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: bez kopēšanas ASCII validācija, reģistra neievērojoša salīdzināšana un virkņu dekodēšana
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: vienas baites, CRLF un tukšās rindas atdalītāja atrašana

### Fiksētie buferi un teksta baišu pārvēršanas rīki

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: veselo skaitļu lasīšana no norādītas `BytesView` nobīdes
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: mazā gala tieša lasīšana un rakstīšana, orientēta uz `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: abpusēja pārvēršana starp Latin-1 baitem un vienas baites JS virkņu

## Veiktspējas novērtējums

${ ./bench.md }

Novērtēšanas avota kods un zīmēšanas skripts pieejami [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
