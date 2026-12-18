# buf

জিরো-কপি স্কেলেবল বাইট বাফার, স্লাইডিং স্ট্রিম রিড বাফার এবং লিটল-এন্ডিয়ান/বিগ-এন্ডিয়ান পূর্ণসংখ্যা রাইট-রিড লাইব্রেরি, যা Native, Wasm-GC, Wasm এবং JS—সব লক্ষ্য পরিবেশকেই সমর্থন করে।

`FixedArray[Byte]`-কে নিম্নস্তরের সংযুক্ত সংরক্ষণ হিসেবে ব্যবহার করে; রাইট পক্ষের `ByteBuf` ইনলাইন পূর্ণসংখ্যা লেখা এবং ইন-প্লেস পুনর্ভর্তি প্রদান করে, আর রিড পক্ষের `ReadBuf` গড়ে রৈখিক সময়ের স্লাইডিং উইন্ডো এবং জিরো-কপি পূর্ণসংখ্যা, ASCII, UTF-8 ও লাইন-ডিলিমিটার অনুসন্ধান প্রদান করে; নিষ্ক্রিয় অবস্থায় ফিরে এলে সংরক্ষণ কমিয়ে মেমোরি ফেরত দেয়।

## ব্যবহারের উদাহরণ

`moon.pkg`-এ ইনপোর্ট করুন:

```moonbit
import {
  "anydb/api/buf",
}
```

`ByteBuf` ব্যবহার করে বাইনারি বার্তা তৈরি করে দৈর্ঘ্য প্যাচ করুন এবং `ReadBuf` ব্যবহার করে ডেটা প্যাকেট স্ট্রিমিংভাবে পার্স করুন:

```moonbit
// ধারণক্ষমতার ইঙ্গিত অনুযায়ী রাইট বাফার তৈরি করুন, ক্রমানুসারে আইডেন্টিফায়ার, প্লেসহোল্ডার দৈর্ঘ্য এবং পেইলোড লিখুন
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// স্লাইডিং রিড বাফার ব্যবহার করে ফিল্ড ও লাইন-ডিলিমিটার ধাপে ধাপে পড়ুন
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## ইন্টারফেস বিবরণ

### রাইট বাফার

- `ByteBuf(capacity?)`: অপশনাল প্রাথমিক ধারণক্ষমতা অনুযায়ী রাইট বাফার তৈরি করে
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: লেখা বাইটের সংখ্যা, নিম্নস্তরের ধারণক্ষমতা এবং `FixedArray[Byte]` পরীক্ষা করে
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: বাফার পুনর্ব্যবহার, দৈর্ঘ্য পরিবর্তন অথবা নিষ্ক্রিয় অবস্থায় ধারণক্ষমতা কমানো
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: একক বাইট, নির্দিষ্ট দৈর্ঘ্যের অ্যারে খণ্ড, `BytesView`, UTF-8 টেক্সট এবং জিরো-অ্যালোকেশন দশমিক পূর্ণসংখ্যা যোগ করে
- `utf8_byte_length(text)`: `write_string_utf8`-এর সমতুল্য UTF-8 বাইট দৈর্ঘ্য জিরো-অ্যালোকেশনে গণনা করে
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: লিটল-এন্ডিয়ান পূর্ণসংখ্যা যোগ করে এবং ইন-প্লেস পুনর্ভর্তি করে
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: বিগ-এন্ডিয়ান পূর্ণসংখ্যা যোগ করে এবং ইন-প্লেস পুনর্ভর্তি করে
- `view()` / `to_bytes()`: লেখা অংশের জিরো-কপি `BytesView` ফেরত দেয় অথবা অপরিবর্তনীয় `Bytes` রপ্তান করে

### স্লাইডিং রিড বাফার

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: স্থায়ী ধারণক্ষমতা এবং নিষ্ক্রিয় অবস্থায় পুনরুদ্ধারের সীমাসহ স্ট্রিমিং রিড বাফার তৈরি করে
- `push(chunk)` / `consume(n)` / `clear()`: নতুন খণ্ড যোগ করে, কনজিউম উইন্ডো সামনে সরায় এবং সীমা অতিক্রম করে কনজিউম শূন্য হলে স্থায়ী ধারণক্ষমতায় ফিরে ধারণক্ষমতা কমায়
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: অপড়া উইন্ডো পরীক্ষা করে, ইনডেক্সভিত্তিক পড়া, জিরো-কপি ভিউ স্লাইসিং এবং বাইট নিষ্কাশন সমর্থন করে
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: কপি ছাড়াই বিগ-এন্ডিয়ান ও লিটল-এন্ডিয়ান পূর্ণসংখ্যা পড়ে
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: SWAR-ভিত্তিক জিরো-অ্যালোকেশন সাইনযুক্ত দশমিক ASCII পূর্ণসংখ্যা বিশ্লেষণ এবং ওভারফ্লো যাচাই
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: জিরো-কপি ASCII যাচাই, বড়-ছোট অক্ষর উপেক্ষা করে তুলনা এবং স্ট্রিং ডিকোডিং
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: একক বাইট, CRLF এবং খালি লাইনের বিভাজনস্থল অনুসন্ধান করে

### স্থির বাফার এবং টেক্সট-বাইট রূপান্তরকর্মী

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: `BytesView`-এর নির্দিষ্ট অফসেট থেকে পূর্ণসংখ্যা পড়ে
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: `FixedArray[Byte]`-এর জন্য সরাসরি লিটল-এন্ডিয়ান রিড-রাইট
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Latin-1 বাইট এবং একক-বাইট JS স্ট্রিংয়ের দ্বিমুখী রূপান্তর

## কর্মদক্ষতা মূল্যায়ন

${ ./bench.md }

মূল্যায়নের সোর্স কোড এবং চিত্র তৈরির স্ক্রিপ্টের জন্য [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench) দেখুন।
