# buf

مكتبة لـ "النسخ الصفري" قابلة للتوسيع لتخزين البايتات المؤقت، ومخزن قراءة تدفقي بنافذة منزلقة، وقراءة/كتابة الأعداد الصحيحة بنظامَي little-endian وbig-endian، مع دعم الأهداف Native وWasm-GC وWasm وJS.

يعتمد على `FixedArray[Byte]` كطبقة تخزين سفلية متصلة؛ يوفّر جانب الكتابة `ByteBuf` كتابةً مضمنةً للأعداد الصحيحة وإعادة ملءٍ في الموقع الأصلي، بينما يوفّر جانب القراءة `ReadBuf` نافذةً منزلقة بزمن خطي مُتوسَّط واسترجاعًا بالنسخ الصفري للأعداد الصحيحة وASCII وUTF-8 وفواصل الأسطر، مع تقليص السعة وإرجاع الذاكرة عند الخمول.

## مثال على الاستخدام

استدعاء في `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

استخدم `ByteBuf` لتجميع رسائل ثنائية وإعادة تعبئة الطول، واستخدم `ReadBuf` لتحليل حزم البيانات بشكل تيار:

```moonbit
// إنشاء مخزن كتابة بسعة مقترحة، ثم كتابة المعرّف وطول الحيز المخصص والحمولة بالتسلسل
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// استخدام مخزن القراءة المنزلق لقراءة الحقول وفواصل الأسطر تدريجيًا
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## مرجع الواجهة

### مخزن الكتابة المؤقت

- `ByteBuf(capacity?)`: إنشاء مخزن كتابة بسعة أولية اختيارية
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: الاستعلام عن عدد البايتات المكتوبة، والسعة السفلية، و`FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: إعادة استخدام المخزن المؤقت، أو تعديل الطول، أو تقليصه عند الخمول
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: إلحاق بايت واحد، أو مقطع من مصفوفة ثابتة الطول، أو `BytesView`، أو نص UTF-8، أو عدد عشري دون تخصيص ذاكرة
- `utf8_byte_length(text)`: حساب طول UTF-8 دون تخصيص ذاكرة، بحيث يتطابق مع بايتات `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: إلحاق أعداد صحيحة بنظام little-endian وإعادة ملء في الموقع الأصلي
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: إلحاق أعداد صحيحة بنظام big-endian وإعادة ملء في الموقع الأصلي
- `view()` / `to_bytes()`: إرجاع `BytesView` بالنسخ الصفري للجزء المكتوب، أو تصدير `Bytes` غير قابلة للتغيير

### مخزن القراءة المنزلق

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: إنشاء مخزن قراءة تدفقي بسعة دائمة وحدٍّ أقصى لاستعادة الذاكرة عند الخمول
- `push(chunk)` / `consume(n)` / `clear()`: إلحاق أجزاء جديدة، وتحريك نافذة الاستهلاك للأمام، وتقليص السعة وإعادتها إلى السعة الدائمة عند تجاوز الحد واستهلاك كل البيانات
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: الاستعلام عن نافذة البيانات غير المقروءة، ودعم القراءة بالمؤشر، وإنشاء شرائح عرض بالنسخ الصفري واستخراج البايتات
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: قراءة أعداد صحيحة بنظامَي big-endian وlittle-endian دون نسخ
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: تحليل أعداد عشرية ASCII موجبة وسالبة دون تخصيص ذاكرة باستخدام SWAR، مع التحقق من التجاوز
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: التحقق من ASCII بالنسخ الصفري، والمقارنة مع تجاهل حالة الأحرف، وفك ترميز النصوص
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: البحث عن موضع بايت واحد، أو CRLF، أو سطر فارغ

### أدوات التحويل بين المخازن الثابتة وبايتات النصوص

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: قراءة أعداد صحيحة من `BytesView` عند إزاحة محددة
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: قراءة وكتابة مباشرة بنظام little-endian على `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: تحويل ثنائي الاتجاه بين بايتات Latin-1 وسلاسل JS أحادية البايت

## تقييم الأداء

${ ./bench.md }

راجع [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench) للاطلاع على شيفرة الاختبار وسكربتات الرسم.
