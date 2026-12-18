# anydb/icode

کتابخانهٔ ستونی سریال‌سازی و بازسریال‌سازی باینری MoonBit با هدف دوگانهٔ Native (LLVM) و Wasm-GC، دارای سازگاری بایت‌به‌بایت با پروتکل سیم لیتل-اندین نسخهٔ Rust `icode` و نسخهٔ JS `@i18n.site/icode`.

فیلدهای هم‌نوع به‌صورت ستونی بازآرایی می‌شوند و با ترکیب فشرده‌سازی بیت، ترمیم PFOR، فرهنگ رشته‌ای تکه‌تکه و کانال‌های SIMD v128 / اسکالر، توان انتقال بالا و حجم کدگذاری پایین را هم‌زمان تأمین می‌کنند.

## نصب و پیکربندی

وابستگی‌های زمان اجرا را به پروژه اضافه کرده و ابزار خط فرمان تولید کد را نصب کنید:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

در دایرکتوری بسته‌ای که به کدگذاری و کدگشایی نیاز دارد، `moon.pkg` را پیکربندی کنید (با استفاده از فضای نام ویژگی‌های ابزار خارجی MoonBit به نام `#icode.*`؛ کامپایلر بدون هیچ هشدار است و نیازی به غیرفعال‌کردن هیچ اخطاری نیست):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## شروع سریع

روی ساختار یا شماره، `#icode._` را مشخص کنید (یا به‌طور جداگانه `#icode.encode` / `#icode.decode` را مشخص کنید):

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

`icode-gen` را اجرا کنید تا کد کدنویسی/بازسازی `*.icode.mbt` در همان دایرکتوری تولید شود (برای حالت تأیید CI از `icode-gen --check` استفاده کنید):

```bash
icode-gen
icode-gen --check
```

در کد کسب‌وکار مستقیماً سریال‌سازی یا بازسریال‌سازی انجام دهید:

```moonbit
// کدنویسی و بازسازی مستقیم
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// بازاستفاده از بافر خروجی برای کاهش تخصیص حافظه
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// حداکثر طول بازسازی سفارشی (جلوگیری از ورودی‌های بدفرمِ خصمانه)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## ساختار ماژول‌ها

- `anydb/icode/lib`: هستهٔ زمان اجرای باینری ستونی (`Encode`، `Decode`، `Out`، `IcodeError`، واکتیسمگرهای فشرده‌سازی SIMD و اسکالر)
- `anydb/icode/ast`: کتابخانه تجزیه‌وتحلیل سینتاکس `#icode.*` و تولید کد بر پایه `moonbitlang/parser`
- `anydb/icode/icode-gen`: ابزار مستقل قابل‌اجرای تولید کد `icode-gen` که کد منبع را اسکن و `*.icode.mbt` تولید می‌کند

## ارزیابی عملکرد

بر اساس چهار مجموعهٔ معیار `log`، `mesh`، `minecraft_savedata`، `mk48`، مقایسهٔ `moonbitlang/protobuf` رسمی با `@json` در حالت Native (Apple M2 Max) و Wasm-GC (moonrun release):

- در مقایسه با `moonbitlang/protobuf`: میانگین هندسی نرخ گذر سریال‌سازی در هر دو هدف 16.5 برابر افزایش (Native 31.0x، Wasm-GC 8.8x)، کدگشایی 10.8 برابر افزایش (Native 8.9x، Wasm-GC 13.0x)، حجم اولیه 57.5% کاهش
- در مقایسه با `core/json`: میانگین هندسی نرخ گذر سریال‌سازی در هر دو هدف 23.6 برابر افزایش (Native 33.1x، Wasm-GC 16.8x)، کدگشایی 28.8 برابر افزایش (Native 26.7x، Wasm-GC 31.1x)، حجم اولیه 87.6% کاهش

![مقایسه نرخ گذر سریال‌سازی و کدگشایی MoonBit (Native و Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![مقایسهٔ حجم کدنویسی MoonBit (icode، moonbitlang/protobuf، JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
