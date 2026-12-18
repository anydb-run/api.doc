# crc

مکمل طور پر MoonBit میں تیار کردہ سرکلر ریڈنڈنسی چیک لائبریری، جو Native، Wasm-GC، Wasm اور JS اہداف کو سپورٹ کرتی ہے۔

اس میں CRC16-XMODEM، CRC16-CCITT-FALSE، نیز متوازی ٹیبل لوک اپ سے بہتر بنائے گئے CRC32 اور CRC32C شامل ہیں، اور انکریمنٹل اسٹریمنگ کیلکولیٹر کے ساتھ GF(2) میٹرکس انضمام انٹرفیس بھی فراہم کیا گیا ہے۔

## استعمال کی مثال

`moon.pkg` میں شامل کریں:

```moonbit
import {
  "anydb/api/crc",
}
```

ایک بار میں حساب لگائیں یا بلاک وار انکریمنٹل حساب لگا کر چیک سمز کو ضم کریں:

```moonbit
// CRC16-XMODEM، CRC32 اور CRC32C کو ایک بار میں حساب کریں
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// بلاک وار انکریمنٹل حساب کے بعد ری سیٹ کر کے دوبارہ استعمال کریں
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// دونوں ڈیٹا حصوں کے چیک سمز کو اصل ڈیٹا کے بغیر ضم کریں
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## الگورتھمز اور خصوصیات

- تمام انٹرفیس `BytesView` قبول کرتے ہیں، شیپنگ میں پڑھنے کے لیے نقل کی ضرورت نہیں
- CRC32 اور CRC32C سلائس ٹیبل لوک اپ مین لُپ استعمال کرتے ہیں، ہر تکرار میں ایک ساتھ کئی بائٹس پروسیس کرکے بڑے ڈیٹا بلاکس کی تھروپٹ بڑھاتے ہیں
- `crc32_combine` اور `crc32c_combine` GF(2) میٹرکس فاسٹ پاور پر مبنی ہیں، جو لوگارتھمک وقت میں حصوں کے چیک سمز کو ضم کرتے ہیں

## انٹرفیس کی وضاحت

### سولہ بٹ چیک سم

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: بائٹ شیپ یا خالص ASCII اسٹرنگ کا CRC16-XMODEM ایک بار میں حساب کریں (ابتدائی قدر تمام صفر ہے، کلسٹر سلاٹ ہیشنگ کے لیے موزوں ہے)
- `crc16_ccitt(data)`: CRC16-CCITT-FALSE کو ایک بار میں حساب کریں
- `Crc16::xmodem()` / `Crc16::ccitt()`: انکریمنٹل کیلکولیٹر بنائیں، `update(chunk)`، `finalize()`، `reset()` کے ساتھ استعمال کریں

### بائیس بٹ چیک سم

- `crc32(data)` / `crc32c(data)`: IEEE 802.3 اور Castagnoli چیک سمز کو ایک بار میں حساب کریں
- `Crc32::ieee()` / `Crc32::castagnoli()`: انکریمنٹل کیلکولیٹر بنائیں، `update(chunk)`، `finalize()`، `reset()` کے ساتھ استعمال کریں
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: دو مجاور حصوں کے چیک سمز کو ضم کر کے منسلک ڈیٹا کا چیک سم بنائیں

سورس کوڈ اور ٹیسٹ [crc](https://github.com/anydb-run/api/tree/main/crc) میں دیکھیں۔
