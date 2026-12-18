# buf

የዜሮ-ኮፒ ማሳደግ የሚችል ባይት ነጠላ፣ የሚንቀሳቀስ ፍሰት ክንጢ ነጠላ እና የግዙፍ/ትንሽ ፊት እንቁላት ማንቀባ/መጻጫ ሙያ ነጠላ፤ በአንድ ጊዜ Native፣ Wasm-GC፣ Wasm እና JS ዓላማዎችን ይጸዋል።

`FixedArray[Byte]`ን መሠረታዊ ቀጥታዊ ማከማቻ ሆኖ፣ የመጻጫ በኩል `ByteBuf` ውስጥ እንቁላት ማጻጻትና በመጀመሪያ ቦታ መሟል ይቀርባል፤ የክንጢ በኩል `ReadBuf` አማካይ ርቀት ጊዜ የሚንቀሳቀስ መስቀል፣ ዜሮ-ኮፒ እንቁላት፣ ASCII፣ UTF-8 እና ረገት ተነስታ ፍተሻ ይቀርባል፤ በአንቀሳቃኝነት ጊዜ ግንኙነትን ይመልሳል።

## የመጠቀም ምሳሌ

በ `moon.pkg` ውስጥ ግባጭ፦

```moonbit
import {
  "anydb/api/buf",
}
```

`ByteBuf` በመጠቀም ባይናሪ መልክቶችን ማስቀመጥና ርዝመትን መሟል፣ `ReadBuf` በመጠቀም ዳታ ጥቅልዎችን በፍሰት መተንተን፦

```moonbit
// በጥልቀት ግልጽነት መሰረት መጻጫ ነጠላ ፍጠር፣ በቅደም ተከተል መለያ፣ ቦታ ርዝመትና ክፍ ተጫብ ጻፍ
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// የሚንቀሳቀስ ክንጢ ነጠላ በመጠቀም ሜልዶችንና ረገት ተነስታዎችን ተኩላዊ አንቃ
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## የመገቢያ መግለጫ

### መጻጫ ነጠላ

- `ByteBuf(capacity?)`፡ በአማራጭ መጀመሪያ ጥልቀት መሰረት መጻጫ ነጠላ ፍጠር
- `length()` / `capacity()` / `is_empty()` / `raw_data()`፡ የተጻጸሩ ባይቶችን ቁጥር፣ መሠረታዊ ጥልቀትና `FixedArray[Byte]` ይፈትሹ
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`፡ ነጠላን እንደገና ማጠቀም፣ ርዝመትን መስተጓጎል ወይም በአንቀሳቃኝነት ጊዜ መቀነስ
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`፡ ሀሳ ባይት፣ ቋሚ ርዝመት ንጽህና ክፍል፣ `BytesView`፣ UTF-8 ጽሑፍና ዜሮ ምደባ ዴሲማል እንቁላት ጨምር
- `utf8_byte_length(text)`፡ ከ `write_string_utf8` ባይቶች ጋር ገጽገጽ ያላቸውን UTF-8 ርዝመት በዜሮ ምደባ ይገምቱ
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`፡ የትንሽ ፊት እንቁላት ማከልና በመጀመሪያ ቦታ መሟል
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`፡ የግዙፍ ፊት እንቁላት ማከልና በመጀመሪያ ቦታ መሟል
- `view()` / `to_bytes()`፡ የተጻጸረ ክልል ዜሮ-ኮፒ `BytesView` ወይም ረጅም ጊዜ `Bytes` ይመልሳሉ

### የሚንቀሳቀስ ክንጢ ነጠላ

- `ReadBuf(warm_capacity?, max_idle_capacity?)`፡ ቋሚ ጥልቀትና የአንቀሳቃኝነት ማስመልስ ገደብ ያላቸውን የፍሰት ክንጢ ነጠላ ፍጠር
- `push(chunk)` / `consume(n)` / `clear()`፡ ክፍሎችን ጨምር፣ የፍጆታ መስቀልን ወደፊት አጥብቅ፣ ከገደብ በላይ ሲጠብቀው ዜሮ ሲጠባቅም ወደ ቋሚ ጥልቀት ቀንስ
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`፡ ያልተነበበ መስቀልን ፈትሽ፣ ቅጽል ማንቀባ፣ ዜሮ-ኮፒ ግምት ክፍልና ባይታ ማውጣትን ይደግፋሉ
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`፡ ኮፒ ያልተደረገ ግዙፍ ፊትና ትንሽ ፊት እንቁላት ማንቀባ
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`፡ በ SWAR ላይ ገቢ ጊዜ ዜሮ ምደባ ምልክት ያለው ዴሲማል ASCII እንቁላት መተንተንና የማፋቻ ማረጋገጫ
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`፡ ዜሮ-ኮፒ ASCII ፍተሻ፣ ከብርጭታ/ደብቅ ባያጠቃሰ ምሳሌ ንፅፅፍና ጽሑፍ ማፈጽፍ
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`፡ ሀሳ ባይት፣ CRLF እና ባዶ ረገት መለያዎችን ፍትሽ

### ቋሚ ነጠላና ጽሑፍ ባይታ ማቀያየሪ መሣሪያዎች

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`፡ `BytesView` ውስጥ የተሰጠ ቅጽል ቦታ ላይ ያሉ እንቁላትን አንቃ
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`፡ ለ `FixedArray[Byte]` ቀጥታ የትንሽ ፊት ማንቀባና መጻጫ
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`፡ Latin-1 ባይቶችና ሀሳ ባይት JS ጽሑፍ በሁለቱም አቅጣጫ ማቀያየር

## የፍጥነት ፍተሻ

${ ./bench.md }

የፍተሻ የመነሻ ኮድና የመሳሪያ ስክሪፖት በ [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench) ውስጥ ይመልከቱ።
