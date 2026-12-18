# crc

MoonBit সম্পূৰ্ণতে ৰচিত চিকেল ৰেডাণ্ডেন্সি চেক লাইব্ৰেৰি, যিয়ে Native, Wasm-GC, Wasm আৰু JS টাৰ্গেট একেলগে সমৰ্থন কৰে।

অন্তৰ্নিহিত CRC16-XMODEM, CRC16-CCITT-FALSE, লগতে সমান্তৰাল টেবুল-লুপ্ ৰৈফাইনমেণ্টযুক্ত CRC32 আৰু CRC32C, আৰু ইনক্ৰিমেণ্টেল ষ্ট্ৰীমিং কেলকুলেটৰ আৰু GF(2) মেট্ৰিক্স মিলেজ ইণ্টাৰফেছ প্ৰদান কৰে।

## ব্যৱহাৰৰ উদাহৰণ

`moon.pkg`-ত অন্তৰ্ভুক্ত কৰক:

```moonbit
import {
  "anydb/api/crc",
}
```

এবাৰতে গণনা কৰক অথবা খণ্ডে খণ্ডে ইনক্ৰিমেণ্টেল গণনা কৰি চেকছাম একত্ৰিত কৰক:

```moonbit
// এবাৰতে CRC16-XMODEM, CRC32 আৰু CRC32C গণনা কৰক
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// খণ্ডে খণ্ডে ইনক্ৰিমেণ্টেল গণনাৰ পিছত ৰিজেট কৰি পুনৰ ব্যৱহাৰ কৰক
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// মূল ডেটা নথকাকৈ দুটা ডেটা-খণ্ডৰ চেকছাম একত্ৰিত কৰিব পাৰি
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## এলগৰিদম আৰু বৈশিষ্ট্য

- সকলো ইণ্টাৰফেছ `BytesView` গ্ৰহণ কৰে; খণ্ডে খণ্ডে পঢ়াত কপিৰ প্ৰয়োজন নাই
- CRC32 আৰু CRC32C-এ চ্লাইচ-টেবুল প্ৰধান লুপ ব্যৱহাৰ কৰে; প্ৰতিটো ইটাৰেশ্যনত একে সময়তে একাধিক বাইট প্ৰসাৰিত কৰি ডাঙৰ ডেটা-খণ্ডৰ থ্ৰুপুট বৃদ্ধি কৰে
- `crc32_combine` আৰু `crc32c_combine` GF(2) মেট্ৰিক্স দ্ৰুত ঘাতৰ ওপৰত ভিত্তি কৰি লগাৰিদমিক সময়াৱলীত খণ্ডিত চেকছাম একত্ৰিত কৰে

## ইণ্টাৰফেছৰ বিৱৰণ

### ষোল্ল-বিট চেকছাম

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: বাইট স্লাইচ অথবা বিশুদ্ধ ASCII ষ্ট্ৰিংৰ CRC16-XMODEM এবাৰতে গণনা কৰে (প্ৰাৰম্ভিক মান সম্পূৰ্ণ শূন্য, ক্লাষ্টাৰ স্লট হেছৰ বাবে উপযোগী)
- `crc16_ccitt(data)`: CRC16-CCITT-FALSE এবাৰতে গণনা কৰে
- `Crc16::xmodem()` / `Crc16::ccitt()`: ইনক্ৰিমেণ্টেল কেলকুলেটৰ নিৰ্মাণ কৰে; `update(chunk)`, `finalize()`, `reset()`-ৰ সৈতে ব্যৱহাৰ কৰিব পাৰি

### বত্ৰিশ-বিট চেকছাম

- `crc32(data)` / `crc32c(data)`: IEEE 802.3 আৰু Castagnoli চেকছাম এবাৰতে গণনা কৰে
- `Crc32::ieee()` / `Crc32::castagnoli()`: ইনক্ৰিমেণ্টেল কেলকুলেটৰ নিৰ্মাণ কৰে; `update(chunk)`, `finalize()`, `reset()`-ৰ সৈতে ব্যৱহাৰ কৰিব পাৰি
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: কাষে কাষে থকা দুটা চেকছাম একত্ৰিত কৰি সংযোজিত ডেটাৰ চেকছাম প্ৰদান কৰে

উৎসকোড আৰু পৰীক্ষা [crc](https://github.com/anydb-run/api/tree/main/crc)-ত চাওক।
