# anydb/icode

Native (LLVM) ও Wasm-GC — দুটি লক্ষ্যের জন্য নির্মিত MoonBit-এর কলাম-ভিত্তিক বাইনারি সিরিয়ালাইজেশন ও ডিসিরিয়ালাইজেশন লাইব্রেরি, যা Rust-সংস্করণের `icode` এবং JS-সংস্করণের `@i18n.site/icode`-এর সঙ্গে লিটল-এন্ডিয়ান প্রোটোকল অনুযায়ী বাইট-দর-বাইট পারস্পরিক-সম্মিলনযোগ্য।

একই ধরনের ফিল্ডগুলো কলাম অনুযায়ী পুনর্বিন্যস্ত করা হয়; বিট কম্প্রেশন, PFOR এক্সেপশন রিপেয়ার, স্ট্রিং সেকশনাল ডিকশনারি এবং v128 SIMD / স্কেলার চ্যানেল একত্রে উচ্চ থ্রুপুট ও কম এনকোডিং আকার—দুটোই নিশ্চিত করে।

## ইনস্টলেশন ও কনফিগারেশন

প্রজেক্টে রানটাইম নির্ভরতা যোগ করে কোড জেনারেশনের কমান্ড-লাইন টুল ইনস্টল করুন:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

যেসব প্যাকেজের ডিরেক্টরিতে এনকোড/ডিকোড প্রয়োজন, সেখানে `moon.pkg` কনফিগার করুন (MoonBit-এর এক্সটার্নাল টুল প্রপার্টি নেমস্পেস `#icode.*` ব্যবহার করা হয়েছে; কম্পাইলারে শূন্য ওয়ার্নিং, কোনো অ্যালার্ট বন্ধ করার প্রয়োজন নেই):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## দ্রুত শুরু

স্ট্রাক্ট বা এনামের উপর `#icode._` অ্যানোটেশন দিন (অথবা আলাদাভাবে `#icode.encode` / `#icode.decode` অ্যানোটেশন দিন):

```moonbit
#icode._
pub enum Kind {
  Sensor
  Gateway
}

#icode._
pub struct Metric {
  id : UInt
  kind : Kind
  label : String
  value : Float
}
```

`icode-gen` চালিয়ে একই ডিরেক্টরিতে `*.icode.mbt` এনকোড-ডিকোড কোড জেনারেট করুন (CI ভেরিফিকেশন মোডে `icode-gen --check` ব্যবহার করুন):

```bash
icode-gen
icode-gen --check
```

ব্যবসায়িক কোডে সরাসরি সিরিয়ালাইজ বা ডিসিরিয়ালাইজ করুন:

```moonbit
// সরাসরি এনকোডিং ও ডিকোডিং
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// মেমরি অ্যালোকেশন কমাতে আউটপুট বাফার পুনঃব্যবহার
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// কাস্টম ডিকোডিং দৈর্ঘ্যের সীমা (দুর্ভাবনাপূর্ণ বিকৃত ইনপুট প্রতিরোধে)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## মডিউলের গঠন

- `anydb/icode/lib`: কোর কলাম-ভিত্তিক বাইনারি রানটাইম (`Encode`, `Decode`, `Out`, `IcodeError`, SIMD ও স্কেলার কম্প্রেশন ডিকোডার)
- `anydb/icode/ast`: `moonbitlang/parser`-ভিত্তিক `#icode.*` সিনট্যাক্স পার্সিং ও কোড জেনারেটর লাইব্রেরি
- `anydb/icode/icode-gen`: স্বাধীন এক্সিকিউটেবল কোড জেনারেটর `icode-gen`, যা সোর্স কোড স্ক্যান করে `*.icode.mbt` জেনারেট করে

## কর্মদক্ষতা মূল্যায়ন

`log`, `mesh`, `minecraft_savedata`, `mk48` — এই চারটি বেঞ্চমার্কের ভিত্তিতে Native (Apple M2 Max) ও Wasm-GC (moonrun release)-এ অফিসিয়াল `moonbitlang/protobuf` এবং `@json`-এর সঙ্গে তুলনা:

- `moonbitlang/protobuf`-এর তুলনায়: ডুয়াল-টার্গেট সিরিয়ালেসনের জ্যামিতিক গড় থ্রুপুট ১৬.৫x বৃদ্ধি (Native 31.0x, Wasm-GC 8.8x), ডিসিরিয়ালেসন 10.8x বৃদ্ধি (Native 8.9x, Wasm-GC 13.0x), মূল সাইজ 57.5% হ্রাস
- `core/json`-এর তুলনায়: ডুয়াল-টার্গেট সিরিয়ালেসনের জ্যামিতিক গড় থ্রুপুট 23.6x বৃদ্ধি (Native 33.1x, Wasm-GC 16.8x), ডিসিরিয়ালেসন 28.8x বৃদ্ধি (Native 26.7x, Wasm-GC 31.1x), মূল সাইজ 87.6% হ্রাস

![MoonBit সিরিয়ালেসন ও ডিসিরিয়ালেসন থ্রুপুট তুলনা (Native ও Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit এনকোডিং আকারের তুলনা (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
