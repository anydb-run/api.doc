# anydb/icode

Native (LLVM) আৰু Wasm-GC—দুয়ো লক্ষ্যৰ বাবে নিৰ্মিত MoonBit স্তম্ভভিত্তিক বাইনাৰী সেৰিয়েলাইজেচন আৰু ডিছেৰিয়েলাইজেচন লাইব্ৰেৰী, Rust সংস্কৰণৰ `icode` আৰু JS সংস্কৰণৰ `@i18n.site/icode`-ৰ সৈতে লিটল-এণ্ডিয়ান ৱায়া প্ৰ'ট'কলত বাইট-স্তৰত পৰস্পৰ-অভিযোজিত।

একে ধৰণৰ ফিল্ডসমূহক স্তম্ভৰ ভিত্তিত পুনৰ্গঠন কৰি বিট কম্প্ৰেছন, PFOR ব্যতিক্ৰম-সংস্কাৰ, ষ্ট্ৰিং ছেগমেণ্ট ডিক্সনেৰী আৰু v128 SIMD / স্কেলাৰ চেনেল একত্ৰিত কৰা হৈছে, যাৰ ফলত উচ্চ থ্ৰুপুট আৰু কম এনক'ডিং আকাৰ দুয়োটা প্ৰাপ্ত হয়।

## ইনষ্টলাচন আৰু কনফিগাৰেচন

প্ৰ'জেক্টত ৰানটাইম নিৰ্ভৰতা যোগ কৰি ক'ড জেনাৰেচন কমাণ্ড-লাইন টুল ইনষ্টল কৰক:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

যিবোৰ পেকেজত এনক'ড-ডিক'ড কৰাৰ প্ৰয়োজন, সেইবোৰৰ ডাইৰেক্টৰীত `moon.pkg` কনফিগাৰ কৰক (MoonBit-ৰ বাহ্যিক টুলৰ পৰিপৰিচি-নেমস্পেচ `#icode.*` ব্যৱহাৰ কৰি; কম্পাইলাৰত কোনো সতৰ্কবাণী নাই, কোনো সতৰ্কবাণী বন্ধ কৰাৰ প্ৰয়োজন নাই):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## দ্ৰুত আৰম্ভণি

ষ্ট্ৰাক্টাৰ বা এনুমৰ ওপৰত `#icode._` লেবেল দিয়ক (বা পৃথকভাৱে `#icode.encode` / `#icode.decode` লেবেল দিয়ক):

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

`icode-gen` চলাই একে ডাইৰেক্টৰীত `*.icode.mbt` এনক'ড-ডিছেৰ'ড ক'ড জেনেৰেট কৰক (CI ৰেচন মোডত `icode-gen --check` ব্যৱহাৰ কৰক):

```bash
icode-gen
icode-gen --check
```

বিজনেছ ক'ডত প্ৰত্যক্ষেই সেৰিয়েলাইজ বা ডিছেৰিয়েলাইজ কৰক:

```moonbit
// প্ৰত্যক্ষ এনক'ডিং আৰু ডিছেৰ'ডিং
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// মেমৰি এল'কেচন কমাবলৈ আউটপুট বাফাৰ পুনৰ ব্যৱহাৰ কৰক
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// কাষ্টম ডিছেৰ'ড লেংথ লিমিট (দুৰ্ভাৱনাপূৰ্ণ বিকৃত ইনপুট ৰোধ কৰিবলৈ)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## মডিউলৰ গঠন

- `anydb/icode/lib`: মূল স্তম্ভভিত্তিক বাইনাৰী ৰানটাইম (`Encode`, `Decode`, `Out`, `IcodeError`, SIMD আৰু স্কেলাৰ কম্প্ৰেছন ডিক'ডাৰ)
- `anydb/icode/ast`: `moonbitlang/parser`-ৰ ওপৰত নিৰ্মিত `#icode.*` ছিন্টেক্স পাৰ্ছিং আৰু কোড জেনেৰেটৰ লাইব্ৰেৰী
- `anydb/icode/icode-gen`: স্বতন্ত্ৰ এক্সিকিউটেবল ক'ড জেনাৰেটৰ টুল `icode-gen`, মূল ক'ড স্কেন কৰি `*.icode.mbt` জেনেৰেট কৰে

## কাৰ্যক্ষমতা পৰীক্ষা

`log`, `mesh`, `minecraft_savedata`, `mk48`—এই চাৰিটা বেঞ্চমাৰ্কৰ ভিত্তিত Native (Apple M2 Max) আৰু Wasm-GC (moonrun release) ত অফিচিয়েল `moonbitlang/protobuf` আৰু `@json`-ৰ সৈতে তুলনা কৰা হৈছে:

- `moonbitlang/protobuf`-ৰ তুলনাত: দুয়ো টার্গেটৰ বাবে ছিৰিয়ালাইজেচনৰ জ্যামিতিক গড় থ্ৰুপুট 16.5x বৃদ্ধি পাইছে (Native 31.0x, Wasm-GC 8.8x), ডি-ছিৰিয়ালাইজেচন 10.8x বৃদ্ধি পাইছে (Native 8.9x, Wasm-GC 13.0x), মূল সাইজ 57.5% হ্ৰাস পাইছে
- `core/json`-ৰ তুলনাত: দুয়ো টার্গেটৰ বাবে ছিৰিয়ালাইজেচনৰ জ্যামিতিক গড় থ্ৰুপুট 23.6x বৃদ্ধি পাইছে (Native 33.1x, Wasm-GC 16.8x), ডি-ছিৰিয়ালাইজেচন 28.8x বৃদ্ধি পাইছে (Native 26.7x, Wasm-GC 31.1x), মূল সাইজ 87.6% হ্ৰাস পাইছে

![MoonBit-ৰ ছিৰিয়ালাইজেচন আৰু ডি-ছিৰিয়ালাইজেচনৰ থ্ৰুপুট তুলনা (Native আৰু Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit এনক'ডিং আকাৰ তুলনা (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
