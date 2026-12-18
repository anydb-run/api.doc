# anydb/icode

مكتبة MoonBit للتسلسل وإلغاء التسلسل الثنائي العمودي، موجهة لبيئتي Native (LLVM) وWasm-GC معًا، وتضمن توافقًا تامًا بايتًا ببايت مع الإصدار الخاص بلغة Rust من `icode` وإصدار JS من `@i18n.site/icode` ضمن بروتوكول الترتيب little-endian.

تُعاد تجميع الحقول المتماثلة حسب الأعمدة، مع دمج ضغط البتات، وتصحيح استثناءات PFOR، وقاموس مجزأ للسلاسل النصية، وقنوات v128 SIMD/المتجهات، لتحقيق إنتاجية عالية وحجم ترميز منخفض في آنٍ معًا.

## التثبيت والإعداد

أضف تبعيات وقت التشغيل إلى المشروع وثبّت أداة سطر الأوامر لتوليد الكود:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

في دليل الحزمة المطلوب الترميز والتفكيك فيه، هَيِّئ `moon.pkg` (باستخدام مساحة أسماء خصائص أدوات MoonBit الخارجية `#icode.*`، بدون أيّ تحذيرات من المُجمِّع، ولا حاجة لإيقاف أيّ تنبيه):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## البدء السريع

ضَع على البنية أو التعداد علامة `#icode._` (أو اضع علامة `#icode.encode` / `#icode.decode` بشكل منفصل):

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

شغّل `icode-gen` لتوليد كود الترميز وفك الترميز بصيغة `*.icode.mbt` في الدليل نفسه (استخدم `icode-gen --check` في وضع التحقق ضمن التكامل المستمر):

```bash
icode-gen
icode-gen --check
```

استخدم التسلسل أو إلغاء التسلسل مباشرةً في كود التطبيق:

```moonbit
// الترميز وفك الترميز مباشرةً
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// إعادة استخدام مخزن الإخراج المؤقت لتقليل تخصيص الذاكرة
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// تحديد حد أقصى مخصص لطول البيانات المفككة (للوقاية من المدخلات المشوهة الخبيثة)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## مكونات الوحدة

- `anydb/icode/lib`: بيئة التشغيل الأساسية للتسلسل الثنائي العمودي (`Encode` و`Decode` و`Out` و`IcodeError`، بالإضافة إلى مفككات ضغط SIMD والمتجهات)
- `anydb/icode/ast`: مكتبة لتحليل صيغة `#icode.*` وتوليد الكود المبنية على `moonbitlang/parser`
- `anydb/icode/icode-gen`: أداة مستقلة قابلة للتنفيذ لتوليد الكود تُدعى `icode-gen`، تقوم بفحص الكود المصدري وتوليد ملفات `*.icode.mbt`

## تقييم الأداء

استنادًا إلى أربع مجموعات معيارية هي `log` و`mesh` و`minecraft_savedata` و`mk48`، تمت المقارنة مع الإصدارين الرسميين `moonbitlang/protobuf` و`@json` على بيئتي Native (Apple M2 Max) وWasm-GC (moonrun release):

- مقارنةً بـ `moonbitlang/protobuf`: ارتفع متوسط إنتاجية التسلسل الهندسي على كلا الهدفين بمقدار 16.5x (Native 31.0x، Wasm-GC 8.8x)، وارتفع فك التسلسل بمقدار 10.8x (Native 8.9x، Wasm-GC 13.0x)، وانخفض الحجم الأصلي بنسبة 57.5%
- مقارنةً بـ `core/json`: ارتفع متوسط إنتاجية التسلسل الهندسي على كلا الهدفين بمقدار 23.6x (Native 33.1x، Wasm-GC 16.8x)، وارتفع فك التسلسل بمقدار 28.8x (Native 26.7x، Wasm-GC 31.1x)، وانخفض الحجم الأصلي بنسبة 87.6%

![مقارنة إنتاجية التسلسل وفك التسلسل في MoonBit (Native وWasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![مقارنة حجم الترميز في MoonBit (icode وmoonbitlang/protobuf وJSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
