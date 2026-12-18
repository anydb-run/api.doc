# buf

জিৰো-কপি স্কেলেবল বাইট বাফাৰ, স্লাইডিং ষ্ট্ৰীমিং ৰিড বাফাৰ আৰু লিটল-এণ্ডিয়ান/বিগ-এণ্ডিয়ান পূৰ্ণসংখ্যা ৰাইট-ৰিড লাইব্ৰেৰী; Native, Wasm-GC, Wasm আৰু JS লক্ষ্য—সকলো সমৰ্থিত।

`FixedArray[Byte]`-কৈ আধাৰস্তৰৰ সুসংযুক্ত ষ্ট’ৰেজ হিচাপে ব্যৱহাৰ কৰা হয়; ৰাইট-পক্ষৰ `ByteBuf`-এ ইনলাইন পূৰ্ণসংখ্যা লিখা আৰু অৰিজিনাল ঠাইত পুনৰ লিখাৰ সুবিধা দিয়ে, ৰিড-পক্ষৰ `ReadBuf`-এ গড়েৰে ৰৈখিক সময়ৰ স্লাইডিং ৱিণ্ড’ আৰু জিৰো-কপি পূৰ্ণসংখ্যা, ASCII, UTF-8 তথা লাইন-ডেলিমিটাৰ অনুসন্ধান প্ৰদান কৰে, আৰু নিষ্ক্ৰিয় অৱস্থাত মেমৰি সংকুচিত কৰি ঘূৰাই দিয়ে।

## ব্যৱহাৰৰ উদাহৰণ

`moon.pkg`-ত অন্তৰ্ভুক্ত কৰক:

```moonbit
import {
  "anydb/api/buf",
}
```

`ByteBuf` ব্যৱহাৰ কৰি বাইনাৰী বাৰ্তা সংযোজিত কৰি দৈৰ্ঘ্য পুনৰ লিখক, আৰু `ReadBuf` ব্যৱহাৰ কৰি পেকেট ডেটা ষ্ট্ৰীমিংভাৱে বিশ্লেষণ কৰক:

```moonbit
// ধাৰণক্ষমতাৰ ইংগিত অনুসৰি ৰাইট বাফাৰ সৃষ্টি কৰি ক্ৰমানুসৰি আইডেণ্টিফায়াৰ, ষ্টেক-কৰা দৈৰ্ঘ্য আৰু ল’ড লিখক
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// স্লাইডিং ৰিড বাফাৰ ব্যৱহাৰ কৰি ক্ষেত্ৰ আৰু লাইন-ডেলিমিটাৰ ক্ৰমবদ্ধভাৱে পঢ়ক
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## ইণ্টাৰফেচৰ বিৱৰণ

### ৰাইট বাফাৰ

- `ByteBuf(capacity?)`: বৈকল্পিক প্ৰাৰম্ভিক ধাৰণক্ষমতা অনুসৰি ৰাইট বাফাৰ সৃষ্টি কৰে
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: লিখা বাইটৰ সংখ্যা, আধাৰস্তৰৰ ধাৰণক্ষমতা আৰু `FixedArray[Byte]` পৰীক্ষা কৰে
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: বাফাৰ পুনৰ ব্যৱহাৰ কৰে, দৈৰ্ঘ্য সমন্বয় কৰে অথবা নিষ্ক্ৰিয় অৱস্থাত সংকুচিত কৰে
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: একক বাইট, স্থিৰ-দৈৰ্ঘ্যৰ অৰে’ৰ অংশ, `BytesView`, UTF-8 টেক্সট আৰু জিৰো-এল’কেচন দশমিক পূৰ্ণসংখ্যা যোগ কৰে
- `utf8_byte_length(text)`: `write_string_utf8`-ৰ সৈতে সমান বাইট দৈৰ্ঘ্যৰ UTF-8 দৈৰ্ঘ্য জিৰো-এল’কেচনেৰে গণনা কৰে
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: লিটল-এণ্ডিয়ান পূৰ্ণসংখ্যা যোগ কৰে আৰু অৰিজিনাল ঠাইত পুনৰ লিখে
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: বিগ-এণ্ডিয়ান পূৰ্ণসংখ্যা যোগ কৰে আৰু অৰিজিনাল ঠাইত পুনৰ লিখে
- `view()` / `to_bytes()`: লিখা অংশৰ জিৰো-কপি `BytesView` ঘূৰাই দিয়ে অথবা অপৰিৱৰ্তনীয় `Bytes` ৰপ্তানি কৰে

### স্লাইডিং ৰিড বাফাৰ

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: স্থায়ী ধাৰণক্ষমতা আৰু নিষ্ক্ৰিয় অৱস্থাত পুনৰুদ্ধাৰৰ সৰ্বোচ্চ সীমাসহ ষ্ট্ৰীমিং ৰিড বাফাৰ সৃষ্টি কৰে
- `push(chunk)` / `consume(n)` / `clear()`: চিঙ্ক যোগ কৰে, কনজুম ৱিণ্ড’ আগুৱাই নিয়ে, আৰু সীমা অতিক্ৰম কৰি কনজুম শূন্য হ’লে স্থায়ী ধাৰণক্ষমতালৈ সংকুচিত কৰে
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: অ-পঢ়া ৱিণ্ড’ পৰীক্ষা কৰে, ইণ্ডেক্স অনুসৰি পঢ়া, জিৰো-কপি ভিউ স্লাইচ আৰু বাইট নিষ্কাশন সমৰ্থন কৰে
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: কপি নকৰাকৈ বিগ-এণ্ডিয়ান আৰু লিটল-এণ্ডিয়ান পূৰ্ণসংখ্যা পঢ়ে
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: SWAR-ভিত্তিক জিৰো-এল’কেচন চাইনড দশমিক ASCII পূৰ্ণসংখ্যা বিশ্লেষণ আৰু অভিয়ায় পৰীক্ষা কৰে
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: জিৰো-কপি ASCII পৰীক্ষা, অক্ষৰ-কেছ উপেক্ষা কৰি তুলনা আৰু ষ্ট্ৰিং ডিক’ডিং কৰে
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: একক বাইট, CRLF আৰু খালী লাইনৰ বিভাজনস্থান অনুসন্ধান কৰে

### স্থিৰ বাফাৰ আৰু টেক্সট-বাইট ৰূপান্তৰ সঁজুলি

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: `BytesView`-ৰ নিৰ্দিষ্ট অফছেটত পূৰ্ণসংখ্যা পঢ়ে
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: `FixedArray[Byte]`-ৰ বাবে প্ৰত্যক্ষ লিটল-এণ্ডিয়ান ৰিড-ৰাইট কৰে
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Latin-1 বাইট আৰু একক-বাইট JS ষ্ট্ৰিংৰ দ্বিমুখী ৰূপান্তৰ কৰে

## কাৰ্যক্ষমতা মূল্যায়ন

${ ./bench.md }

মূল্যায়নৰ ছ’ৰ্ছ ক’ড আৰু চাৰ্ট-তৈয়াৰী স্ক্ৰিপ্ট [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench)-ত উপলব্ধ।
