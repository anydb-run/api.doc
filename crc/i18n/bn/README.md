# crc

সম্পূর্ণ MoonBit-এ বাস্তবায়িত একটি সাইক্লিক রেডান্ড্যান্সি চেক লাইব্রেরি, যা Native, Wasm-GC, Wasm এবং JS—সব টার্গেট সাপোর্ট করে।

এতে অন্তর্নির্মিত CRC16-XMODEM, CRC16-CCITT-FALSE, এবং সমান্তরাল টেবিল-লুকআপ অপ্টিমাইজেশনে সমৃদ্ধ CRC32 ও CRC32C; পাশাপাশি ইনক্রিমেন্টাল স্ট্রিমিং ক্যালকুলেটর এবং GF(2) ম্যাট্রিক্স মার্জ ইন্টারফেসও প্রদান করে।

## ব্যবহারের উদাহরণ

`moon.pkg`-এ ইমপোর্ট করুন:

```moonbit
import {
  "anydb/api/crc",
}
```

একবারে গণনা করুন অথবা ব্লক-ভিত্তিক ইনক্রিমেন্টাল গণনা করে চেকসাম মার্জ করুন:

```moonbit
// একবারে CRC16-XMODEM, CRC32 এবং CRC32C গণনা করুন
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// ব্লক-ভিত্তিক ইনক্রিমেন্টাল গণনার পর রিসেট করে পুনর্ব্যবহার করুন
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// মূল ডেটা ছাড়াই দুটি ডেটা অংশের চেকসাম মার্জ করা যায়
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## অ্যালগরিদম ও বৈশিষ্ট্য

- সব ইন্টারফেস `BytesView` গ্রহণ করে; শাণ্ড পড়ার সময় কপি করার প্রয়োজন নেই
- CRC32 ও CRC32C স্লাইস-ভিত্তিক টেবিল-লুকআপের মূল লুপ ব্যবহার করে; প্রতিটি ইটারেশনে একাধিক বাইট একসাথে প্রসেস করে বড় ডেটা ব্লকের থ্রুপুট বাড়ায়
- `crc32_combine` ও `crc32c_combine` GF(2) ম্যাট্রিক্সের দ্রুত ঘাতভিত্তিক পদ্ধতির ওপর নির্ভর করে লগারিদমিক সময়ে বিভিন্ন অংশের চেকসাম মার্জ করে

## ইন্টারফেস বিবরণ

### ষোল-বিট চেকসাম

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: বাইট স্লাইস বা বিশুদ্ধ ASCII স্ট্রিংয়ের CRC16-XMODEM একবারে গণনা করে (প্রাথমিক মান সম্পূর্ণ শূন্য; ক্লাস্টার স্লট হ্যাশিংয়ে উপযুক্ত)
- `crc16_ccitt(data)`: CRC16-CCITT-FALSE একবারে গণনা করে
- `Crc16::xmodem()` / `Crc16::ccitt()`: ইনক্রিমেন্টাল ক্যালকুলেটর তৈরি করে; `update(chunk)`, `finalize()`, `reset()`-এর সঙ্গে ব্যবহার করুন

### ত্রিশ-দুই-বিট চেকসাম

- `crc32(data)` / `crc32c(data)`: IEEE 802.3 ও Castagnoli চেকসাম একবারে গণনা করে
- `Crc32::ieee()` / `Crc32::castagnoli()`: ইনক্রিমেন্টাল ক্যালকুলেটর তৈরি করে; `update(chunk)`, `finalize()`, `reset()`-এর সঙ্গে ব্যবহার করুন
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: পার্শ্ববর্তী দুটি চেকসাম মার্জ করে সংযুক্ত ডেটার চেকসাম তৈরি করে

সোর্স কোড ও পরীক্ষা দেখুন [crc](https://github.com/anydb-run/api/tree/main/crc)।
