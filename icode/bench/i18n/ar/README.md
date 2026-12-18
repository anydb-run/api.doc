# icode/bench

مجموعة اختبارات معيارية لتسلسل MoonBit، تقارن بين أداء وحجم `icode` و`moonbitlang/protobuf` والمكتبة القياسية `@json` على نفس مجموعة البيانات.

## مجموعة بيانات الاختبار

- `log`: 10 آلاف سجل وصول مهيكّل
- `mesh`: شبكة من 25 ألف رأس مثلث ثلاثي الأبعاد
- `minecraft_savedata`: 500 ملف حفظ لاعب متداخل بعمق
- `mk48`: ألف إطار تحديث فوري للكائنات والتضاريس

## تشغيل التقييم

تشغيل اختبارات release المعيارية على Native وWasm-GC على التوالي:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

تشغيل جميع اختبارات التحقق من الترميز وفك الترميز واختبارات الدخان الخاصة بـ `@bench`:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## تحليل الأداء وإنشاء الرسوم البيانية

جمع عينات النقاط الساخنة من Native Time Profiler (باستخدام `xctrace` على macOS):

```bash
moon run --release --target native --profile icode/bench
```

تصدير الكود الوسيط النصي لـ Wasm-GC (WAT) لتحليل الاستدعاءات المضمنة وفحوصات الحدود:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

معاينة الرسوم البيانية بصيغة SVG التي تقارن بين المكتبات الثلاث محليًا أو رفعها وتحديث وثيقة التقييم:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
