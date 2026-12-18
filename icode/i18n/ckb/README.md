# anydb/icode

کتێبخانەی MoonBit بۆ ڕیزبەندیکردن و پێچانەوەی داتای باینری بە شێوەی ستوونی، کە هەردوو ئامانجی Native (LLVM) و Wasm-GC پشتگیری دەکات و بە پێی ڕێککەوتنی بایت بە بایت لەگەڵ وەشانی Rustی `icode` و وەشانی JSی `@i18n.site/icode`، بە ڕیزبەندی little-endian، هاوکارە.

مەیدانە هاوشێوەکان بەپێی ستوون ڕێکدەخرێنەوە و لەگەڵ پەستاندنی بیت، چاککردنەوەی PFOR، فەرهەنگی پارچەبەندیی زنجیرە و کەناڵی v128 SIMD / سکالەر یەکدەخرێن، بۆ ئەوەی هەم ڕێژەی بەرزی گەواشکردن و هەم قەبارەی کەمی کۆدکردن ڕزgar بکرێن.

## دامەزراندن و ڕێکخستن

وابەستەییەکانی کاتی جێبەجێکردن لە پڕۆژەکەدا زیاد بکە و ئامرازی هێڵی فەرمانی دروستکردنی کۆد دابمەزرێنە:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

لە دایرێکتۆری پاکێتی پێویست بە کۆدکردن و کۆدشکاندندا، `moon.pkg` ڕێکبخەرە (بە بەکارهێنانی ناوڕەوای تایبەتمەندیی ئامرازی دەرەکیی MoonBit، واتە `#icode.*`؛ کۆمپایلەر هیچ ئاگادارکردنەوەیەک نادات و پێویست ناکات هیچ ئاگادارکردنەوەیەک داخستە):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## دەستپێکی خێرا

لەسەر ساختە یان هەڵبژاردەکان، `#icode._` بنووسە (یان بە جیا `#icode.encode` / `#icode.decode` بنووسە):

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

`icode-gen` بەجێبەجێ بکە بۆ دروستکردنی کۆدی کۆدکردن و پێچانەوەی `*.icode.mbt` لە هەمان دایرێکتۆری (لە دۆخی پشکنینی CIدا `icode-gen --check` بەکاربهێنە):

```bash
icode-gen
icode-gen --check
```

لە کۆدی بازرگانی ڕاستەوخۆ داتای ڕیزبەندە یان پێی بچینەوە:

```moonbit
// کۆدکردن و پێچانەوەی ڕاستەوخۆ
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// دووبارە بەکارهێنانی بافەری دەرچوو بۆ کەمکردنەوەی دابەشکردنی بیرگە
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// دیاریکردنی سنووری زۆرترین درێژیی پێچانەوە (بۆ ڕێگری لە داتای خراپەخوازانەی شێواوبوو)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## پێکهاتەی مۆدیولەکان

- `anydb/icode/lib`: کاتی جێبەجێکردنی سەرەکیی باینریی ستوونی (`Encode`، `Decode`، `Out`، `IcodeError`، و پێچەنەوەکارەکانی پەستاندنی SIMD و سکالەر)
- `anydb/icode/ast`: کتێبخانەی شیکاری ڕستەناسیی `#icode.*` و دروستکەری کۆد کە لەسەر `moonbitlang/parser` بنیات نراوە
- `anydb/icode/icode-gen`: ئامرازی جێبەجێکردنی سەربەخۆی دروستکردنی کۆد `icode-gen`، کە کۆدی سەرچاوە دەپشکنێت و `*.icode.mbt` دروست دەکات

## هەڵسەنگاندنی کارایی

بە پشتبەستن بە چوار کۆمەڵەی پێوەری `log`، `mesh`، `minecraft_savedata` و `mk48`، لە Native (Apple M2 Max) و Wasm-GC (moonrun release)دا بەراورد بە `moonbitlang/protobuf` و `@json`ی فەرمی:

- بەراورد بە `moonbitlang/protobuf`: تێکڕای جیۆمەتریی توانای جێبەجێکردنی سێرەیلکردن لە هەردوو ئامانجدا 16.5x زیاد بووە (Native 31.0x، Wasm-GC 8.8x)؛ توانای کۆدشکاندن 10.8x زیاد بووە (Native 8.9x، Wasm-GC 13.0x)؛ قەبارەی سەرەتایی 57.5% کەم بووەتەوە
- بەراورد بە `core/json`: تێکڕای جیۆمەتریی توانای جێبەجێکردنی سێرەیلکردن لە هەردوو ئامانجدا 23.6x زیاد بووە (Native 33.1x، Wasm-GC 16.8x)؛ توانای کۆدشکاندن 28.8x زیاد بووە (Native 26.7x، Wasm-GC 31.1x)؛ قەبارەی سەرەتایی 87.6% کەم بووەتەوە

![بەراوردی توانای سێرەیلکردن و کۆدشکاندنی MoonBit (Native و Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![بەراوردی قەبارەی کۆدکردنی MoonBit (icode، moonbitlang/protobuf، JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
