# buf

သုညကူးယူမှုတိုးချဲ့နိုင်သော ဘိုက် buffer၊ ရွေ့လျားစီးဆင်းဖတ် buffer နှင့် ကြီး/ငယ်အဆုံး အင်တီဂျာဖတ်ရေး library တစ်ခုဖြစ်ပြီး Native၊ Wasm-GC၊ Wasm နှင့် JS ပစ်မှတ်များကို တစ်ပြိုင်နက်ထောက်ပံ့သည်။

`FixedArray[Byte]` ကို အောက်ခံဆက်တိုက်သိုလှောင်မှုအဖြစ် အသုံးပြုထားပြီး၊ ရေးဘက် `ByteBuf` သည် inline အင်တီဂျာရေးသွင်းခြင်းနှင့် မူလနေရာပြန်ဖြည့်ခြင်းကို ပံ့ပိုးပေးသည်၊ ဖတ်ဘက် `ReadBuf` သည် ပျမ်းမျှ linear-time ရွေ့လျားပြတင်းပေါက်နှင့် သုညကူးယူ အင်တီဂျာ၊ ASCII၊ UTF-8 နှင့် မျဉ်းခွဲသင်္ကေတ ရှာဖွေမှုတို့ကို ပံ့ပိုးပေးပြီး၊ idle fallback အခါတွင် shrink လုပ်ကာ memory ကို ပြန်အပ်သည်။

## အသုံးပြုပုံနမူနာ

`moon.pkg` တွင် import ပြုလုပ်ပါ -

```moonbit
import {
  "anydb/api/buf",
}
```

`ByteBuf` ဖြင့် binary message တွေ့စည်းပြီး length ကို ပြန်ဖြည့်ကာ၊ `ReadBuf` ဖြင့် data packet ကို streaming parse ပြုလုပ်ပါ -

```moonbit
// capacity hint ဖြင့် write buffer ဖန်တီးကာ၊ identifier၊ placeholder length နှင့် payload ကို အစဉ်လိုက် ရေးသွင်း
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// ရွေ့လျားဖတ် buffer ဖြင့် field များနှင့် မျဉ်းခွဲသင်္ကေတကို တစ်ပိုင်းချင်း incrementally ဖတ်ရှု
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## interface ရှင်းလင်းချက်

### write buffer

- `ByteBuf(capacity?)`：optional initial capacity ဖြင့် write buffer ဖန်တီး
- `length()` / `capacity()` / `is_empty()` / `raw_data()`：ရေးပြီးသော byte အရေအတွက်၊ အောက်ခံ capacity နှင့် `FixedArray[Byte]` ကို query
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`：buffer ကို reuse၊ length ချိန်ညှိခြင်း သို့မဟုတ် idle အခါ shrink လုပ်ခြင်း
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`：single byte၊ fixed-length array segment၊ `BytesView`၊ UTF-8 text နှင့် zero-allocation decimal integer တွေကို append
- `utf8_byte_length(text)`：`write_string_utf8` နှင့် byte-level မှတ်တိုင်တူသော UTF-8 length ကို zero-allocation ဖြင့် တွက်ချက်
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`：little-endian integer append နှင့် in-place patch
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`：big-endian integer append နှင့် in-place patch
- `view()` / `to_bytes()`：ရေးပြီးသော range ၏ zero-copy `BytesView` ကို ပြန်ပေး သို့မဟုတ် immutable `Bytes` အဖြစ် export

### ရွေ့လျားဖတ် buffer

- `ReadBuf(warm_capacity?, max_idle_capacity?)`：resident capacity နှင့် idle reclaim limit ပါသော streaming read buffer ဖန်တီး
- `push(chunk)` / `consume(n)` / `clear()`：chunk တွေကို append၊ consume window ကို ရှေ့သို့ ရွှေ့၊ limit ကျော်ပြီး consume zero လာသောအခါ resident capacity သို့ shrink
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`：မဖတ်သေးသော window query၊ index access၊ zero-copy view slice နှင့် byte extract ပံ့ပိုး
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`：copy မပါသော big-endian နှင့် little-endian integer read
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`：SWAR အခြေပြု zero-allocation signed decimal ASCII integer parse နှင့် overflow check
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`：zero-copy ASCII check၊ case-insensitive compare နှင့် string decode
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`：single byte၊ CRLF နှင့် blank line separator position ရှာဖွေ

### fixed buffer နှင့် text byte conversion utility

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`：`BytesView` ၏ သတ်မှတ် offset တွင်ရှိသော integer ကို ဖတ်
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`：`FixedArray[Byte]` အတွက် little-endian direct read/write
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`：Latin-1 byte နှင့် single-byte JS string ကို bidirectional conversion

## performance benchmark

${ ./bench.md }

benchmark source code နှင့် plotting script တွေကို [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench) တွင် ကြည့်ရှုနိုင်သည်။
