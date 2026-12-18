# buf

Leabharlann airson buferan bait leudachail gun leithid, buferan leughaidh sruthach le uinneag sleamhnachaidh is leughadh-sgrìobhadh shlàn-àireamhan le òrdughaithe mòr is beag, a' toirt taic do chinn-uidhe Native, Wasm-GC, Wasm is JS.

Cleachdaidh e `FixedArray[Byte]` mar stòradh leantainneach aig an ìre ìosal; air an taobh sgrìobhaidh, bheir `ByteBuf` sgrìobhadh shlàn-àireamhan in-line is lìonadh air an àite; air an taobh leughaidh, bheir `ReadBuf` uinneag sleamhnachaidh le ùine-loidhne chuibheasach is lorg gun leithid airson shlàn-àireamhan, ASCII, UTF-8 is sgaraidhean-loidhne, agus lùghdaichidh e an cuibhreann is tillidh e an cuimhne nuair a bhios e falamh.

## Eisimpleir cleachdaidh

Cuir a-steach ann an `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Cleachd `ByteBuf` gus teachdaireachdan dà-binèir a chruinneachadh agus an fhad a chur air ais, agus cleachd `ReadBuf` gus pacaidean dàta a phàrs gu sruthaiche:

```moonbit
// Cruthaich bhufar sgrìobhaidh a rèir iasgairt comais, sgrìobh comharra, fhad àiteachaidh is luchd gu òrdachd
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Cleachd bhufar leughaidh sleamhnach gus raointean is sgaradairean loidhne a leughadh gu meadhanach
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Mìneachadh eadar-aghaidh

### Bhufar sgrìobhaidh

- `ByteBuf(capacity?)`: Cruthaich bhufar sgrìobhaidh a rèir comas tùsail roghainneil
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: Faigh an àireamh bhiotean a chaidh a sgrìobhadh, comas bunasach is `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: Dèan ath-chleachdadh dhen bhufar, atharraich fhad no lùghdaich comas nuair a tha e neo-ghnàthach
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: Cuir ris aon bhiot, pìos de array le fad seasmhach, `BytesView`, teacsa UTF-8 agus slàn-àireamh dheicheach gun tasgadh
- `utf8_byte_length(text)`: Obraich a-mach fadal UTF-8 gun tasgadh a tha co-ionnan ri bhiotean `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: Cuir ris slàn-àireamhan beag-chearcallach agus cùraich air ais san àite
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: Cuir ris slàn-àireamhan
- `view()` / `to_bytes()`: a' tilleadh `BytesView` gun lethbhreac den roinn air a sgrìobhadh, no a' toirt a-mach `Bytes` gun atharrachadh

### Bùfar leughaidh sleamhnachaidh

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: a' cruthachadh bùfar leughaidh sruthaichte le comas còmhnaidh is crìoch air ais-tharraing staid shocair
- `push(chunk)` / `consume(n)` / `clear()`: a' cur snàithleanan ris, a' gluasad na bhonn caitheamh air adhart, agus a' lùghdachadh chun an comais chòmhnaidh nuair a thig an caitheamh gu neoni às dèidh dha a' chrìoch a dhìon
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: a' ceist a' bhonn leughaidh nach deach a leughadh, a' toirt taic do leughadh le innleuc, gearradh seallaidh gun lethbhreac is toirt a-mach baidh
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: leughadh slàn-àireamhan mòr-chenne is beag-chenne gun lethbhreac
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: mìneachadh slàn-àireamhan deicheach ASCII le comharra gun sgeadachadh stòir a' cleachdadh SWAR, còmhla ri dearbhadh thar-tharbhaidh
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: dearbhadh ASCII gun lethbhreac, coimeas a' leigeil seachad cùis-litir, is dhiog-còdadh sreathan
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: a' lorg àiteachan nan sgaradairean aon-bhaidh, CRLF is loidhne fhalamh

### Uidsgeanan bùfar stèidhichte is tionndadh baidh teacsa

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: a' leughadh slàn-àireamhan aig sgaoileadh sònraichte ann an `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: leughadh is sgrìobhadh dìreach beag-chenne airson `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: tionndadh dà-thaobhach eadar baidh Latin-1 is sreathan JS aon-bhaidh

## Tomhas coileanaidh

${ ./bench.md }

Chithear còd-tùs nan deuchainnean is sgriobtaichean tarraing-chàrtaichean ann am [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
