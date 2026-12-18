# buf

Kitabu cha mbuffa ya byte inayoweza kupanuliwa bila uhamishaji, mbuffa ya usomaji wa mtiririko yenye kuteleza na uwezo wa kusoma na kuandika nambari kamili za little-endian na big-endian, huku ikikidhi malengo ya Native, Wasm-GC, Wasm na JS kwa wakati mmoja.

Kwa kutumia `FixedArray[Byte]` kama hifadhi endelevu ya msingi, upande wa uandishi `ByteBuf` hutoa uandikaji wa nambari kamili kwa inline na urejeshaji mahali pake, upande wa usomaji `ReadBuf` hutoa dirisha linaloteleza lenye muda wa mstari uliosambazwa pamoja na utafutaji wa nambari kamili, ASCII, UTF-8 na alama za kutenganisha mistari bila uhamishaji, na kupunguza ukubwa kisha kurejesha kumbukumbu inapokuwa isiyotumika.

## Mfano wa matumizi

Ingiza katika `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Tumia `ByteBuf` kuunda ujumbe wa binary na kurejesha urefu wake, tumia `ReadBuf` kuchanganua kifurushi cha data kwa mtiririko:

```moonbit
// Tengeneza mbuffa ya uandishi kwa kutumia mkakutano wa ukubwa, kisha andika kwa mpangilio alama, urefu wa nafasi na mizigo
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Tumia mbuffa ya usomaji inayoteleza kusoma viwanja na alama za kutenganisha mistari hatua kwa hatua
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Maelezo ya kiolesura

### Mbuffa ya uandishi

- `ByteBuf(capacity?)`: Tengeneza mbuffa ya uandishi kwa ukubwa wa awali wa hiari
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: Angalia idadi ya byte zilizowekwa, ukubwa wa msingi na `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: Tumia tena mbuffa, rekebisha urefu au punguza ukubwa inapokuwa isiyotumika
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: kuongeza bati moja, kipande cha array ya urefu imara, `BytesView`, maandishi ya UTF-8 na namba kamili ya desimali bila hafali
- `utf8_byte_length(text)`: kutambua urefu wa UTF-8 unaolingana na bita za `write_string_utf8` bila hafali
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: kuongeza namba kamili za mtindo wa le na kujaza mahali pa msingi
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: kuongeza namba kamili za mtindo wa be na kujaza mahali pa msingi
- `view()` / `to_bytes()`: kurudi `BytesView` ya sehemu iliyoundwa bila ukopaji au kutoa `Bytes` isiyobadilika

### Buff ya kusoma inayosogea

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: kutengeneza buff ya kusoma ya mtiririko yenye uwezo wa kudumu na mpaka wa kutorudisha wakati wa upumilio
- `push(chunk)` / `consume(n)` / `clear()`: kuongeza kiasi, kusonga mwindoa wa matumizi mbele, na kupunguza uwezo hadi uwezo wa kudumu baada ya matumizi kupita mpaka kufikia sifuri
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: kutambua mwindoa usiosomwa, kutoa usomeleaji kwa index, ukusanyaji wa mtazamo bila ukopaji na kutolea bita
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: kusoma namba kamili za mtindo wa be na le bila ukopaji
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: kuchambua namba kamili za desimali za ASCII zenye alama kulingana na SWAR bila hafali na kuhakiki overflows
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: ukaguzi wa ASCII bila ukopaji, kulinganisha bila kuzingatia herufu na herufu ndogo, na kuondoa mnyororo
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: kutafuta nafasi ya kugawanya kwa bati moja, CRLF na mstari wa tupu

### Zana za kubadilisha bita za maandishi na buff ya imara

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: kusoma namba kamili katika nafasi ya offset ya `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: kusoma na kuandika moja kwa moja ya mtindo wa le kwa `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: kubadilishana kati ya bita za Latin-1 na mnyororo wa JS wa bati moja

## Ukaguzi wa utendaji

${ ./bench.md }

Tazama chanzo cha ukaguzi wa utendaji na skripti ya michoro kwenye [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
