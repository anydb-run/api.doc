# buf

Llyfrgell bwfer baidiau ymestwydgar heb gopïo, bwfer darllen llifol â ffenestr sleidio a darllen/ysgrifennu cyfanrifau mewn trefn bach/mawr, sy'n cefnogi targedau Native, Wasm-GC, Wasm a JS ar yr un pryd.

Gan ddefnyddio `FixedArray[Byte]` fel storio parhaus sylfaenol, mae `ByteBuf` ar yr ochr ysgrifennu yn darparu ysgrifennu cyfanrifau mewn-linell a llawni'n lleol, tra bod `ReadBuf` ar yr ochr darllen yn darparu ffenestr sleidio â amser llinol cyfartalog a chael cyfanrifau, ASCII, UTF-8 a phosgyffurion llinell heb gopïo, ac yn lleihau a dychwelyd cof pan fydd mewn sefyllgwaith gwag.

## Enghraifft o ddefnydd

Yn `moon.pkg`, ymgorfforwch:

```moonbit
import {
  "anydb/api/buf",
}
```

Defnyddiwch `ByteBuf` i adeiladu neges feicnodol a llenwi'r hyd yn ôl, a defnyddiwch `ReadBuf` i ddadansoddi pecynnau data yn llifo:

```moonbit
// Creu bwfer ysgrifennu yn ôl awgrym cyfanswm, ysgrifennu adnabyddydd, hyd lleoliad a llwyth yn dilynol
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Defnyddio bwfer darllen sleidio i ddarllen meysydd a phosgyffurion llinell yn graddwol
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Esboniad o'r rhyngwyneb

### Bwfer ysgrifennu

- `ByteBuf(capacity?)`: creu bwfer ysgrifennu â chyfanswm cychwynnol dewisol
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: ymholi am nifer y baidiau a ysgrifennwyd, y cyfanswm sylfaenol a `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: aildddefnyddio'r bwfer, addasu hyd neu leihau pan fydd yn wag
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: ychwanegu un baid, darn o fwrdd o hyd sefydlog, `BytesView`, testun UTF-8 a chyfanrifau degol heb neilltuo
- `utf8_byte_length(text)`: cyfrifo hyd UTF-8 sy'n cyfateb i baidiau `write_string_utf8` heb neilltuo
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: ychwanegu cyfanrifau mewn trefn fach a llawni'n lleol
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: ychwanegu cyfanrifau mewn trefn fawr a llawni'n lleol
- `view()` / `to_bytes()`: dychwelyd `BytesView` heb gopïo o'r parth a ysgrifennwyd neu allforio `Bytes` annewidiol

### Bwfer darllen sleidio

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: creu bwfer darllen llifol â chyfanswm parhaus a therfyn uchaf ar adfer pan fydd yn wag
- `push(chunk)` / `consume(n)` / `clear()`: ychwanegu darnau, symud y ffenestr defnydd ymlaen, ac wrth i'r defnydd gyrraedd 0 ar ôl trechu, lleihau'n ôl i'r cyfanswm parhaus
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: ymholi am y ffenestr heb ei darllen, darllen trwy dangen, trinc golwg heb gopïo a thynnu baidiau
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: darllen cyfanrifau mewn trefn fawr ac fach heb gopïo
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: dadansoddi cyfanrifau degol ASCII arwyddog heb neilltuo ar sail SWAR a gwirio gorgyffwrdd
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: gwirio ASCII heb gopïo, cymhariaeth heb ystyried achos a dadgodio llong
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: chwilio am leoliadau un baid, CRLF a gwahanu llinell wag

### Offerynnau bwfer sefydlog a throsi baidiau testun

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: darllen cyfanrifau ar ysgynhwydd penodol mewn `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: darllen/ysgrifennu uniongyrchol mewn trefn fach ar gyfer `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: trosi dwy-ochr rhwng baidiau Latin-1 a strin un-baid JS

## Asesiad perfformiad

${ ./bench.md }

Gweler y cod craidd ymgeisio a'r sgriptiau lluniadu yn [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
