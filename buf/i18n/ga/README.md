# buf

Leabharlann buafair beite inleathnaithe gan chóipeáil, buf léitheoireachta sruthaith le fuinneog sleamhnaithe agus leabharlann léite/scribhinn shlánuimhreacha big-endian agus little-endian, ag tacú le spriocanna Native, Wasm-GC, Wasm agus JS araon.

Úsáidtear `FixedArray[Byte]` mar stóráil leanúnach íochtarach; ar thaobh an scríbhneora, soláthraíonn `ByteBuf` scríobh in-líne slánuimhreacha agus fillteáil in-situ, agus ar thaobh an léitheora, soláthraíonn `ReadBuf` fuinneog sleamhnaithe le ham líneach meánaithe agus cuardach gan chóipeáil do shlánuimhreacha, ASCII, UTF-8 agus marcanna deiridh líne, agus laghdaíonn sé a mhéid agus aistríonn sé cuimhne ar ais ar laghdú nuair a bhíonn sé neamhúsáidte.

## Samplaí úsáide

I `moon.pkg`, tabhair isteach:

```moonbit
import {
  "anydb/api/buf",
}
```

Úsáid `ByteBuf` chun teachtaireacht dhénártha a chumadh agus a fhad a fhilleadh, agus úsáid `ReadBuf` chun pacáiste sonraí a pharsáil go sruthaithe:

```moonbit
// Cruthaigh buf scríbhneoireachta de réir tosaigh tosaigh, agus scríobh in ord an t-aitheantóir, an fhad áitbhreithiúnach agus an lucht
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Úsáid buf léitheoireachta sleamhnaithe chun réimsí agus marcanna deiridh líne a léamh go méadaigh
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Míniú ar an gcomhéadan

### Buf scríbhneoireachta

- `ByteBuf(capacity?)`: Cruthaíonn sé buf scríbhneoireachta de réir tosaigh tosaigh roghnach
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: Fiosraíonn sé líon na mbíteanna a scríobhadh, an tosaigh íochtarach agus an `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: Athúsáid an bhuafair, coigeartaigh an fhad nó laghdaigh é nuair a bhíonn sé neamhúsáidte
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: Cuir béite aonair, codanna sraithe de dhaidí, `BytesView`, téacs UTF-8 agus slánuimhreacha deiciméadacha gan alocaid leis
- `utf8_byte_length(text)`: Ríomh gan alocaid fad UTF-8 atá cothrom le líon na mbíteanna a scríobhfaidh `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: Cuir slánuimhreacha little-endian leis agus déan fillteáil in-situ
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: Cuir slánuimhreacha big-endian leis agus déan fillteáil in-situ
- `view()` / `to_bytes()`: Filleann `BytesView` gan chóipeáil don eagar atá scríofa cheana nó eascraíonn `Bytes` do-athraithe

### Buf léitheoireachta sleamhnaithe

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: Cruthaíonn sé buf léitheoireachta sruthaith le tosaigh sheasta agus uasteorainn athchúrsála nuair a bhíonn sé neamhúsáidte
- `push(chunk)` / `consume(n)` / `clear()`: Cuir codanna leis, bog an fhuinneog íosta chun cinn, agus nuair a sháraítear an teorainn agus a dhéantar an t-íosú a nulláil, laghdaigh an buf ar ais go dtí an tosaigh sheasta
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: Fiosraíonn an fhuinneog nach léadh fós, tacóidh le léamh trí chomhartha suímh, tarraingfidh radharcanna gan chóipeáil agus bainfidh béite amach
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: Léigh slánuimhreacha big-endian agus little-endian gan chóipeáil
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: Parsáil slánuimhreacha ASCII deiciméadacha comharthaite gan alocaid, bunaithe ar SWAR, le seiceáil tharshnámha
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: Seiceáil ASCII gan chóipeáil, comparáid neamhspleách ar chás agus díchódiú slánchain
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: Cuardaigh suíomhanna béite aonair, CRLF agus deighilteoirí líne folmha

### Uirlisí do bhufair sheasta agus do thiontú bíteanna téacs

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: Léigh slánuimhreacha ag suíomh sonraithe i `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: Léamh agus scríobh díreach little-endian ar `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Tiontaigh idir bíteanna Latin-1 agus slánchainn JS aonbhité go dé-threo

## Meastóireacht ar fheidhmíocht

${ ./bench.md }

Féach [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench) le haghaidh an fhoinse meastóireachta agus an script tarraingthe graif.
