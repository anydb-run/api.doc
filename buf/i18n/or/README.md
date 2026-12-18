# buf

ଶୂନ୍ୟ-କପି ସ୍କେଲେବଲ୍ ବାଇଟ୍ ବଫର୍, ସ୍ଲାଇଡିଂ ଷ୍ଟ୍ରିମ୍ ରିଡ୍ ବଫର୍ ଓ ଲିଟିଲ୍-ଏଣ୍ଡିଆନ୍/ବିଗ୍-ଏଣ୍ଡିଆନ୍ ପୂର୍ଣ୍ଣାଙ୍କ ପଠନ-ଲେଖନ ଲାଇବ୍ରେରି, ଏକସାଙ୍ଗରେ Native, Wasm-GC, Wasm ଓ JS ଟାର୍ଗେଟକୁ ସମର୍ଥନ କରେ।

`FixedArray[Byte]` କୁ ଅଧୋସ୍ତରୀୟ ସତତ ସଂରକ୍ଷଣ ଭାବେ ବ୍ୟବହାର କରେ; ଲେଖନ ପକ୍ଷର `ByteBuf` ଇନ୍‌ଲାଇନ୍ ପୂର୍ଣ୍ଣାଙ୍କ ଲେଖନ ଓ ଇନ୍-ପ୍ଲେସ୍ ପ୍ୟାଚିଂ ପ୍ରଦାନ କରେ, ପଠନ ପକ୍ଷର `ReadBuf` ଏମର୍ଜଡ୍ ଲିନିଆର ଟାଇମ୍‌ର ସ୍ଲାଇଡିଂ ୱିଣ୍ଡୋ ଓ ଶୂନ୍ୟ-କପି ପୂର୍ଣ୍ଣାଙ୍କ, ASCII, UTF-8 ଓ ଲାଇନ୍-ଡିଲିମିଟର ଖୋଜା ପ୍ରଦାନ କରେ, ଏବଂ ନିଷ୍କ୍ରିୟ ଅବସ୍ଥାରେ ଫେରିଲେ ସଂକୁଚିତ କରି ମେମୋରି ଫେରାଇ ଦିଏ।

## ବ୍ୟବହାର ଉଦାହରଣ

`moon.pkg` ରେ ଆମଦାନି କରନ୍ତୁ:

```moonbit
import {
  "anydb/api/buf",
}
```

`ByteBuf` ବ୍ୟବହାର କରି ବାଇନାରୀ ସନ୍ଦେଶ ସଂଗଠନ କରନ୍ତୁ ଓ ଦୈର୍ଘ୍ୟକୁ ପ୍ୟାଚ୍ କରନ୍ତୁ, `ReadBuf` ବ୍ୟବହାର କରି ଡାଟାପ୍ୟାକେଟ୍‌କୁ ଷ୍ଟ୍ରିମ୍ ଭାବେ ବିଶ୍ଳେଷଣ କରନ୍ତୁ:

```moonbit
// କ୍ୟାପାସିଟି ହିନ୍ତ ଅନୁସାରେ ଲେଖନ ବଫର୍ ସୃଷ୍ଟି କରନ୍ତୁ; କ୍ରମିକ ଭାବେ ଚିହ୍ନଟକାରୀ, ସ୍ଥାନଧାରୀ ଦୈର୍ଘ୍ୟ ଓ ଲୋଡ୍ ଲେଖନ୍ତୁ
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// ସ୍ଲାଇଡିଂ ରିଡ୍ ବଫର୍ ବ୍ୟବହାର କରି ଫିଲ୍ଡ ଓ ଲାଇନ୍-ଡିଲିମିଟରଗୁଡ଼ିକୁ ଧୀରେ ଧୀରେ ପଢ଼ନ୍ତୁ
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## ଇଣ୍ଟରଫେସ୍ ବିବରଣୀ

### ଲେଖନ ବଫର୍

- `ByteBuf(capacity?)`: ବୈକଳ୍ପିକ ପ୍ରାରମ୍ଭିକ କ୍ୟାପାସିଟି ଅନୁସାରେ ଲେଖନ ବଫର୍ ସୃଷ୍ଟି କରେ
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: ଲେଖାଯାଇଥିବା ବାଇଟ୍ ସଂଖ୍ୟା, ଅଧୋସ୍ତରୀୟ କ୍ୟାପାସିଟି ଓ `FixedArray[Byte]` ପରୀକ୍ଷା କରେ
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: ବଫର୍ ପୁନଃବ୍ୟବହାର, ଦୈର୍ଘ୍ୟ ସମନ୍ୱୟ କିମ୍ବା ନିଷ୍କ୍ରିୟ ଅବସ୍ଥାରେ ସଂକୁଚନ
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: ଏକକ ବାଇଟ୍, ସ୍ଥିର-ଦୈର୍ଘ୍ୟ ଆରେ ଖଣ୍ଡ, `BytesView`, UTF-8 ଟେକ୍ସଟ୍ ଓ ଶୂନ୍ୟ-ଆବଣ୍ଟନ ଦଶମିକ ପୂର୍ଣ୍ଣାଙ୍କ ଯୋଡ଼େ
- `utf8_byte_length(text)`: `write_string_utf8` ର ବାଇଟ୍ ସହ ସମାନ UTF-8 ଦୈର୍ଘ୍ୟକୁ ଶୂନ୍ୟ-ଆବଣ୍ଟନରେ ଗଣନା କରେ
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: ଲିଟିଲ୍-ଏଣ୍ଡିଆନ୍ ପୂର୍ଣ୍ଣାଙ୍କ ଯୋଡ଼ ଓ ଇନ୍-ପ୍ଲେସ୍ ପ୍ୟାଚିଂ
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: ବିଗ୍-ଏଣ୍ଡିଆନ୍ ପୂର୍ଣ୍ଣାଙ୍କ ଯୋଡ଼ ଓ ଇନ୍-ପ୍ଲେସ୍ ପ୍ୟାଚିଂ
- `view()` / `to_bytes()`: ଲେଖାଯାଇଥିବା ଅଂଶର ଶୂନ୍ୟ-କପି `BytesView` ଫେରାଏ କିମ୍ବା ଅପରିବର୍ତ୍ତନୀୟ `Bytes` ଏକ୍ସପୋର୍ଟ କରେ

### ସ୍ଲାଇଡିଂ ରିଡ୍ ବଫର୍

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: ସ୍ଥାୟୀ କ୍ୟାପାସିଟି ଓ ନିଷ୍କ୍ରିୟ ଅବସ୍ଥାରେ ପୁନରୁଦ୍ଧାର ସୀମା ସହିତ ଷ୍ଟ୍ରିମ୍ ରିଡ୍ ବଫର୍ ସୃଷ୍ଟି କରେ
- `push(chunk)` / `consume(n)` / `clear()`: ଖଣ୍ଡ ଯୋଡ଼େ, ଉପଭୋଗ ୱିଣ୍ଡୋକୁ ଆଗକୁ ସରାଏ, ଏବଂ ସୀମା ଟପି ଉପଭୋଗ ଶୂନ୍ୟ ହେଲେ ସ୍ଥାୟୀ କ୍ୟାପାସିଟିକୁ ଫେରାଇବା ପାଇଁ ସଂକୁଚନ କରେ
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: ଅପଢ଼ା ୱିଣ୍ଡୋ ପରୀକ୍ଷା କରେ, ଇଣ୍ଡେକ୍ସ ଆଧାରିତ ପଠନ, ଶୂନ୍ୟ-କପି ଭ୍ୟୁ ସ୍ଲାଇସିଂ ଓ ବାଇଟ୍ ନିଷ୍କାସନକୁ ସମର୍ଥନ କରେ
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: କପି ବିନା ବିଗ୍- ଓ ଲିଟିଲ୍-ଏଣ୍ଡିଆନ୍ ପୂର୍ଣ୍ଣାଙ୍କ ପଠନ
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: SWAR ଆଧାରିତ ଶୂନ୍ୟ-ଆବଣ୍ଟନ ସାଇନ୍‌ଡ ଦଶମିକ ASCII ପୂର୍ଣ୍ଣାଙ୍କ ବିଶ୍ଳେଷଣ ଓ ଓଭରଫ୍ଲୋ ଯାଞ୍ଚ
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: ଶୂନ୍ୟ-କପି ASCII ଯାଞ୍ଚ, କେସ୍-ଅଣଦେଖା ତୁଳନା ଓ ଷ୍ଟ୍ରିଙ୍ଗ୍ ଡିକୋଡିଂ
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: ଏକକ ବାଇଟ୍, CRLF ଓ ଖାଲି ଲାଇନ୍‌ର ବିଭାଜନ ସ୍ଥାନ ଖୋଜେ

### ସ୍ଥିର ବଫର୍ ଓ ଟେକ୍ସଟ୍-ବାଇଟ୍ ରୂପାନ୍ତରଣ ଉପକରଣ

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: `BytesView` ର ନିର୍ଦ୍ଦିଷ୍ଟ ଅଫସେଟ୍‌ରେ ପୂର୍ଣ୍ଣାଙ୍କ ପଢ଼େ
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: `FixedArray[Byte]` ପାଇଁ ସିଧାସଳଖ ଲିଟିଲ୍-ଏଣ୍ଡିଆନ୍ ପଠନ-ଲେଖନ
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Latin-1 ବାଇଟ୍ ଓ ଏକକ-ବାଇଟ୍ JS ଷ୍ଟ୍ରିଙ୍ଗ୍‌ର ଦ୍ୱିମୁଖୀ ରୂପାନ୍ତରଣ

## କାର୍ଯ୍ୟଦକ୍ଷତା ମୂଲ୍ୟାୟନ

${ ./bench.md }

ମୂଲ୍ୟାୟନ ସୋର୍ସ କୋଡ୍ ଓ ଚାର୍ଟ ସ୍କ୍ରିପ୍ଟ ପାଇଁ [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench) ଦେଖନ୍ତୁ।
