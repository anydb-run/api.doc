# buf

జీరో-కాపీ స్కేలబుల్ బైట్ బఫర్, స్లైడింగ్ స్ట్రీమింగ్ రీడ్ బఫర్ మరియు లిటిల్/బిగ్-ఎండియన్ పూర్ణాంక రీడ్-రైట్ లైబ్రరీ; Native, Wasm-GC, Wasm మరియు JS టార్గెట్‌లను మద్దతు ఇస్తుంది.

`FixedArray[Byte]`ను అడుగుస్థాయి నిరంతర సంగ్రహణగా ఉపయోగిస్తుంది; రైట్ వైపు `ByteBuf` ఇన్‌లైన్ పూర్ణాంక రాయడం మరియు ఇన్-ప్లేస్ ప్యాచ్‌నింగ్‌ను అందిస్తుంది, రీడ్ వైపు `ReadBuf` అమర్త్‌ైజ్డ్ లీనియర్ టైమ్‌తో స్లైడింగ్ విండో మరియు జీరో-కాపీ పూర్ణాంకాలు, ASCII, UTF-8, లైన్ డెలిమిటర్ వెతకడాన్ని అందిస్తుంది, ఖాళీ స్థితిలో సైజ్‌ను తగ్గించి మెమరీని తిరిగి ఇస్తుంది.

## ఉపయోగ ఉదాహరణ

`moon.pkg`లో ఇంపోర్ట్ చేయండి:

```moonbit
import {
  "anydb/api/buf",
}
```

`ByteBuf`తో బైనరీ సందేశాన్ని అసెంబుల్ చేసి పొడవును ప్యాచ్ చేయండి, `ReadBuf`తో డేటా ప్యాకెట్‌లను స్ట్రీమింగ్‌గా పార్స్ చేయండి:

```moonbit
// సామర్థ్య సూచన ప్రకారం రైట్ బఫర్‌ను సృష్టించి, గుర్తింపు, ప్లేస్‌హోల్డర్ పొడవు మరియు పేలోడ్‌ను క్రమంగా రాయండి
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// స్లైడింగ్ రీడ్ బఫర్‌తో ఫీల్డ్‌లు మరియు లైన్ డెలిమిటర్లను ఇంక్రిమెంటల్‌గా చదవండి
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## ఇంటర్‌ఫేస్ వివరణ

### రైట్ బఫర్

- `ByteBuf(capacity?)`: ఎంపికాత్మక ప్రారంభ సామర్థ్యంతో రైట్ బఫర్‌ను సృష్టించడం
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: రాసిన బైట్ల సంఖ్య, అడుగుస్థాయి సామర్థ్యం మరియు `FixedArray[Byte]`ను పరిశీలించడం
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: బఫర్‌ను పునఃఉపయోగించడం, పొడవును సర్దుబాటు చేయడం లేదా ఖాళీ సమయంలో సైజ్‌ను తగ్గించడం
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: ఒక బైట్, స్థిర-పొడవు అరే క్షేత్రం, `BytesView`, UTF-8 టెక్స్ట్ మరియు జీరో-అల్లోకేషన్ దశాంశ పూర్ణాంకాన్ని జోడించడం
- `utf8_byte_length(text)`: `write_string_utf8`తో సమానమైన UTF-8 బైట్ పొడవును జీరో-అల్లోకేషన్‌తో గణించడం
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: లిటిల్-ఎండియన్ పూర్ణాంకాలను జోడించడం మరియు ఇన్-ప్లేస్ ప్యాచ్‌నింగ్
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: బిగ్-ఎండియన్ పూర్ణాంకాలను జోడించడం మరియు ఇన్-ప్లేస్ ప్యాచ్‌నింగ్
- `view()` / `to_bytes()`: రాసిన పరిధి యొక్క జీరో-కాపీ `BytesView`ను తిరిగి ఇవ్వడం లేదా మార్పులైంపు లేని `Bytes`గా ఎగుమతి చేయడం

### స్లైడింగ్ రీడ్ బఫర్

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: స్థిర సామర్థ్యం మరియు ఖాళీ పునరుద్ధరణ పరిమితితో కూడిన స్ట్రీమింగ్ రీడ్ బఫర్‌ను సృష్టించడం
- `push(chunk)` / `consume(n)` / `clear()`: చంక్‌లను జోడించడం, కన్స్యూమ్ విండోను ముందుకు తరలించడం; పరిమితిని దాటిన తర్వాత కన్స్యూమ్‌ను శూన్యం చేసినప్పుడు స్థిర సామర్థ్యానికి తిరిగి సైజ్‌ను తగ్గించడం
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: చదవని విండోను పరిశీలించడం, ఇండెక్స్-ఆధారిత రీడింగ్, జీరో-కాపీ వ్యూ స్లైసింగ్ మరియు బైట్ ఎక్స్‌ట్రాక్షన్‌ను మద్దతు ఇవ్వడం
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: కాపీ లేకుండా బిగ్-ఎండియన్ మరియు లిటిల్-ఎండియన్ పూర్ణాంకాలను చదవడం
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: SWAR ఆధారిత జీరో-అల్లోకేషన్ సైన్‌డ్ దశాంశ ASCII పూర్ణాంక పార్సింగ్ మరియు ఓవర్‌ఫ్లో తనిఖీ
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: జీరో-కాపీ ASCII తనిఖీ, కేస్-అదృశ్య పోలిక మరియు స్ట్రింగ్ డీకోడింగ్
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: ఒక బైట్, CRLF మరియు ఖాళీ లైన్ డెలిమిటర్‌ల స్థానాలను వెతకడం

### స్థిర బఫర్ మరియు టెక్స్ట్-బైట్ రూపాంతర సాధనాలు

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: `BytesView`లో నిర్దిష్ట ఆఫ్‌సెట్ వద్ద పూర్ణాంకాలను చదవడం
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: `FixedArray[Byte]`కు సంబంధించిన లిటిల్-ఎండియన్ నేరుగా రీడ్-రైట్
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Latin-1 బైట్‌లు మరియు సింగిల్-బైట్ JS స్ట్రింగ్‌ల మధ్య ద్విదిశాత్మక రూపాంతరం

## పనితీరు మదింపు

${ ./bench.md }

మదింపు సోర్స్ కోడ్ మరియు గ్రాఫ్ స్క్రిప్ట్‌లు [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench)లో ఉన్నాయి.
