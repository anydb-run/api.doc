# icode/lib

مكتبة أساسية للتسلسل وفك التسلسل الثنائي القائم على الأعمدة في MoonBit، موجهة نحو منصتي Native (LLVM) و Wasm-GC.

تُعاد تجميع الحقول من نفس النوع وضغطها حسب الأعمدة، بما يوازن بين الحجم الصغير وإنتاجية عالية، مع الحفاظ على اتساق بروتوكول little-endian مع إصدار Rust من `icode`.

## تقييم الأداء

${ ./bench.md }

## أمثلة على التثبيت والاستخدام

تثبيت التبعيات وأدوات توليد الكود:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

في ملف `moon.pkg`، استورد وقت التشغيل (تنتمي `#icode.*` إلى مساحة أسماء سمات أدوات MoonBit الخارجية، دون أي تحذيرات من المُترجم):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

أضف الوسم `#icode._` إلى البنية أو التعداد، ثم شغّل `icode-gen` لتوليد كود الترميز وفك الترميز بصيغة `*.icode.mbt`، ثم استدعه مباشرة:

```moonbit
// ترميز وفك ترميز مباشران
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// إعادة استخدام مخزن الإخراج لتقليل تخصيص الذاكرة
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// تحديد حد أقصى مخصص لطول فك الترميز (لمنع المدخلات الخبيثة المشوهة)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## الواجهات الأساسية

- `encode`: تسلسل قيمة تطبّق `Encode` إلى تدفق بايتات حتمي بترتيب little-endian
- `encode_with_out`: تسلسل البيانات باستخدام مخزن `Out` لإعادة استخدامه
- `decode`: فك ترميز قيمة تطبّق `Decode` باستخدام الحد الأقصى الافتراضي، ويُرمي `IcodeError` عند الفشل
- `decode_with_limit`: فك ترميز باستخدام حد أقصى مخصص لطول العمود
- `Out::new` / `Out::clear`: إنشاء وإعادة تعيين مخزن ترميز قابل لإعادة الاستخدام
- `IcodeError`: تعداد لأخطاء فك الترميز (يتضمن تجاوز الحدود، والتشوهات في الترميز، وفشل التحقق من UTF-8، وتكرار المفاتيح، وغيرها)
