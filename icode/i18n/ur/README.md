# anydb/icode

نیٹیو (LLVM) اور Wasm-GC دونوں مقاصد کے لیے MoonBit کالمائی بائنری سیرلائزیشن اور ڈی سیرلائزیشن لائبریری، جو Rust کی `icode` اور JS کی `@i18n.site/icode` کے ساتھ لیٹل اینڈین وائر پروٹوکول میں بائیٹ با بائیٹ مطابقت برقرار رکھتی ہے۔

اسی قسم کے فیلڈز کالم کے لحاظ سے دوبارہ ترتیب دی جاتی ہیں؛ بیٹ کمپریشن، PFOR آؤٹ لئر ریپئر، اسٹرنگ سیکمڈ ڈکشنری اور v128 SIMD / اسکیلر چینلز کے مجموعے کے ذریعے ہائی تھروٹ پٹ اور کم انکوڈنگ سائز دونوں یقینی کیے جاتے ہیں۔

## انسٹالیشن اور ترتیبات

پروجیکٹ میں رن ٹائم انحصار شامل کریں اور کوڈ جنریشن کمانڈ لائن ٹول انسٹال کریں:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

انکوڈنگ/ڈیکوڈنگ درکار پیکج ڈائریکٹری میں `moon.pkg` کی ترتیب کریں (MoonBit بیرونی ٹول ایٹریبیوٹ نیم اسپیس `#icode.*` استعمال کرتے ہوئے، کمپائلر صفر وارننگز، کسی وارننگ کو غیر فعال کرنے کی ضرورت نہیں):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## فوری آغاز

ساخت یا امیون پر `#icode._` کا نشان لگائیں (یا الگ سے `#icode.encode` / `#icode.decode` کا نشان لگائیں):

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

`icode-gen` چلا کر اسی ڈائریکٹری میں `*.icode.mbt` انکوڈنگ/ڈی کوڈنگ کوڈ پروڈیوس کریں (سی آئی ویلیڈیشن موڈ میں `icode-gen --check` استعمال کریں):

```bash
icode-gen
icode-gen --check
```

بزنس کوڈ میں براہ راست سیرلائز یا ڈی سیرلائز کریں:

```moonbit
// براہ راست انکوڈنگ اور ڈی کوڈنگ
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// آؤٹ پٹ بفر ری یوز کر کے میموری ایلوکیشن کم کریں
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// کسٹم ڈی کوڈینگ لمیٹڈ لیانگتھ (مکارم مہیب انپیٹ سے حفاظت)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## ماڈیول ڈھانچہ

- `anydb/icode/lib`: مرکزی کالمائی بائنری رن ٹائم (`Encode`، `Decode`، `Out`، `IcodeError`، SIMD اور اسکیلر کمپریشن ڈی کوڈر)
- `anydb/icode/ast`: `moonbitlang/parser` پر مبنی `#icode.*` سِنٹیکس پریسنگ اور کوڈ جنریٹر لائبریری
- `anydb/icode/icode-gen`: آزاد ایکسیکیٹر بل کوڈ جنریشن ٹول `icode-gen`، سورس کوڈ اسکین کر کے `*.icode.mbt` پروڈیوس کرتا ہے

## پرفارمنس ایولویشن

`log`، `mesh`، `minecraft_savedata`، `mk48` چار بنچ مارک گروپس پر مبنی؛ نیٹیو (Apple M2 Max) اور Wasm-GC (moonrun release) کے تحت سرکاری `moonbitlang/protobuf` اور `@json` کا موازنہ:

- `moonbitlang/protobuf` کے مقابلے میں: دونوں ٹارگیٹس کی سیرلائزیشن ہندسی اوسط تھروٹپٹ میں 16.5x اضافہ (Native 31.0x، Wasm-GC 8.8x)، ڈی سیرلائزیشن میں 10.8x اضافہ (Native 8.9x، Wasm-GC 13.0x)، بنیادی حجم میں 57.5% کمی
- `core/json` کے مقابلے میں: دونوں ٹارگیٹس کی سیرلائزیشن ہندسی اوسط تھروٹپٹ میں 23.6x اضافہ (Native 33.1x، Wasm-GC 16.8x)، ڈی سیرلائزیشن میں 28.8x اضافہ (Native 26.7x، Wasm-GC 31.1x)، بنیادی حجم میں 87.6% کمی

![MoonBit سیرلائزیشن اور ڈی سیرلائزیشن تھروٹپٹ کا موازنہ (Native اور Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit انکوڈنگ سائز کا موازنہ (icode، moonbitlang/protobuf، JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
