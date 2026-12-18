# anydb/icode

Native (LLVM) ۋە Wasm-GC ئىككى قىسىم ئارغىمىش نۆقىلىسىگە قارىغان MoonBit ستۇن شەكىللىك ئىككىلىك سېرىيلاشتۇرۇش ۋە دېسېرىيلاشتۇرۇش كودلاش كودى، Rust نۇسخىسى `icode` ۋە JS نۇسخىسى `@i18n.site/icode` بىلەن كىچىك ئۇچى سىم پروتوكولى ئارقىلىق ھەر بىر بىت ئوخشىمىغان بولىدۇ.

ئوخشاش خىل مەيدانلار ستۇن بويىچە قايتا گۇرۇپپىلىنىدۇ، بىت قىسىش، PFOR ئانومال تۈزىتىش، تېكىست بۆلۈك سۆزلۈك ۋە v128 SIMD / سكالار كېڭلىكى بىلەن بىرلەشتۈرۈلۈپ، يۇقىرى ئۆتكۈزۈش ۋە تۆۋەن كودلاش چوڭلۇقىغا ئۇلايدۇ.

## ئورنىتىش ۋە تەڭشەش

لايىھىدە ھەرىكەتتىكى باغلانغۇچنى قوشۇپ، كود پەيدا قىلىش سەپ قۇرۇلۇشىنى ئورنىتىڭ:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

كودلاش-كوددىن ئاچىشقا ئېھتىياجلىق پاكېت قىسقۇچىدا `moon.pkg` نى تەڭشەڭ (MoonBit سىرتقى قورال ئۈستى نام بوشلۇقى `#icode.*` نى قوللىنىدۇ، كومپىلىياتور ھېچقانداق ئاگاھلاندۇرۇش چىقارمايدۇ، ھېچقانداق ئاگاھلاندۇرۇشنى ئۆچۈرۈشنىڭ ھاجىتى يوق)：

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## تېز باشلاش

قۇرۇلما ياكى ئېنۇمېراتسىيەگە `#icode._` بەلگىسىنى قويۇڭ (ياكى ئايرىم ھالدا `#icode.encode` / `#icode.decode` بەلگىسىنى قويۇڭ)：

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

`icode-gen` نى قۇرۇلۇپ ئوخشاش مەيداندىكى `*.icode.mbt` كودلاش ۋە كودلاشتۇرۇش كودىنى پەيدا قىلىڭ (CI تەكشۈرۈش ھالىتىدە `icode-gen --check` ئىشلىتىلىدۇ):

```bash
icode-gen
icode-gen --check
```

ئىش كودىدا بىۋاسىتە سېرىيلاشتۇرۇش ۋە دېسېرىيلاشتۇرۇش قىلىڭ:

```moonbit
// بىۋاسىتە كودلاش ۋە كودلاشتۇرۇش
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// چىقىش بۇففېرىنى قايتا ئىشلىتىپ ھەم يەدەك ئورنىنى ئازايتىش
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// ئۆزلەشتۈرۈلگەن دېكودلاش ئۇزۇنلۇق يۇقىرى چەكلىمىسى (يامان نىيەتلىك خاتا كىرگۈزۈشنىڭ ئالدىنى ئېلىش)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## مودۇل قۇرۇلمىسى

- `anydb/icode/lib`：ئاساسىي تۈزۈك شەكىللىك ئىككىلىك runtime (`Encode`، `Decode`، `Out`، `IcodeError`، SIMD ۋە ئۆلچەملىك قىسىش دېكودلاشتۇرغۇچ)
- `anydb/icode/ast`: `moonbitlang/parser` غا ئاساسلانغان `#icode.*` گرامماتىكىسىنى تەھلىل قىلىش ۋە كود ھاسىل قىلىش كۇتۇپخانىسى
- `anydb/icode/icode-gen`：مۇستەقىل ئىجرا قىلىنىدىغان كود ھاسىللانغۇچ قورال `icode-gen`، مەنبە كودىنى سىكان قىلىپ `*.icode.mbt` ھاسىل قىلىدۇ

## ئىقتىدار باھالىنىشى

`log`، `mesh`، `minecraft_savedata`، `mk48` تۆت گۇرۇپپا ئاساسىي لايىھە بويىچە، Native (Apple M2 Max) ۋە Wasm-GC (moonrun release) شارائىتىدا رەسمىي `moonbitlang/protobuf` بىلەن `@json` نى سېلىشتۇرۇش:

- `moonbitlang/protobuf` غا سېلىشتۇرغاندا: ئىككى نىشانلىق سېرىياللاشنىڭ گېئومېتىرىك ئوتتۇرىچە ئىشلەپچىقىرىشى 16.5x ئاشتى (Native 31.0x، Wasm-GC 8.8x)، سېرىياللاشتىن ئاچىش 10.8x ئاشتى (Native 8.9x، Wasm-GC 13.0x)، ئەسلى ھەجىم 57.5% كىچىكلەيدۇ
- `core/json` غا سېلىشتۇرغاندا: ئىككى نىشانلىق سېرىياللاشنىڭ گېئومېتىرىك ئوتتۇرىچە ئىشلەپچىقىرىشى 23.6x ئاشتى (Native 33.1x، Wasm-GC 16.8x)، سېرىياللاشتىن ئاچىش 28.8x ئاشتى (Native 26.7x، Wasm-GC 31.1x)، ئەسلى ھەجىم 87.6% كىچىكلەيدۇ

![MoonBit نىڭ سېرىياللاش ۋە سېرىياللاشتىن ئاچىش ئىشلەپچىقىرىشى سېلىشتۇرۇشى (Native ۋە Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit كودلاش ھۆججەت چوڭلۇقى سېلىشتۇرمىسى (icode، moonbitlang/protobuf، JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
