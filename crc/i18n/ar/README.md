# crc

مكتبة لفحص التكافؤ الدوري (CRC) مُنفَّذة بالكامل بلغة MoonBit، تدعم أهداف Native وWasm-GC وWasm وJS.

تتضمن مدمجًا خوارزميات CRC16-XMODEM وCRC16-CCITT-FALSE، إلى جانب CRC32 وCRC32C المحسَّنين بجداول بحث متوازية، وتوفر حاسبة تدفق تراكمية وواجهة لدمج عبر مصفوفات GF(2).

## أمثلة على الاستخدام

استورد الحزمة في `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

احسب قيمة الفحص دفعة واحدة، أو احسبها تراكميًا على أجزاء ثم ادمجها:

```moonbit
// حساب CRC16-XMODEM وCRC32 وCRC32C دفعة واحدة
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// إعادة استخدام الحاسبة بعد الحساب التراكمي على أجزاء وإعادة الضبط
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// دمج قيم فحص مقطعين من البيانات دون الحاجة إلى النص الأصلي
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## الخوارزميات والميزات

- تقبل جميع الواجهات `BytesView`، ولا تتطلب قراءة البيانات المقسَّمة أي نسخ.
- تستخدم CRC32 وCRC32C حلقات رئيسية قائمة على جداول بحث مقطَّعة، بحيث تعالج عدة بايتات في كل تكرار لزيادة إنتاجية البيانات الضخمة.
- تعتمد `crc32_combine` و`crc32c_combine` على الرفع السريع للقوة لمصفوفات GF(2) لدمج قيم فحص الأجزاء في زمن لوغاريتمي.

## تفاصيل الواجهات

### فحص 16 بت

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: تحسب CRC16-XMODEM دفعة واحدة لشريحة بايتات أو لسلسلة ASCII خالصة (القيمة الأولية كلها أصفار، ومناسبة لتجزئة خانات العناقيد).
- `crc16_ccitt(data)`: تحسب CRC16-CCITT-FALSE دفعة واحدة.
- `Crc16::xmodem()` / `Crc16::ccitt()`: تنشئ حاسبة تراكمية تُستخدم مع `update(chunk)` و`finalize()` و`reset()`.

### فحص 32 بت

- `crc32(data)` / `crc32c(data)`: تحسب قيم فحص IEEE 802.3 وCastagnoli دفعة واحدة.
- `Crc32::ieee()` / `Crc32::castagnoli()`: تنشئ حاسبة تراكمية تُستخدم مع `update(chunk)` و`finalize()` و`reset()`.
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: تدمج قيم فحص مقطعين متجاورين في قيمة فحص للبيانات المدمجة.

راجع [crc](https://github.com/anydb-run/api/tree/main/crc) للاطلاع على الكود المصدري والاختبارات.
