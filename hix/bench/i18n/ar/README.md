# hix/bench

مجموعة اختبارات معيارية دقيقة لإطار عمل RPC واختبارات أداء جدولة شاملة من طرف إلى طرف لـ `hix`، تغطي ترميز وفك ترميز بروتوكول الخطوط، وترميز ملفات تعريف الارتباط (Cookie)، وتوزيع الطلبات المتزامنة على الخادم، مع مقارنتها بالتنفيذ المرجعي الأصلي لـ `hix` بلغة Rust.

يمكن الاطلاع على المكونات الأساسية في [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) و[hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) و[hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## طريقة التشغيل

تشغيل الاختبارات المعيارية للإصدار الإنتاجي (release) في بيئة Native أو Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

تشغيل المجموعة الكاملة من الاختبارات المعيارية لبيئات Native وWasm-GC ومجموعة Rust المرجعية وإخراج ملخص النتائج:

```bash
bun ./hix/bench/script/run.js
```

## بنود التقييم

- `frame_encode_16` / `frame_encode_into_16`: الترميز المستقل لإطارات الاستجابة المجمعة وإعادة استخدام المخزن المؤقت للترميز
- `frame_decode_16` / `frame_decode_view_16`: فك ترميز كامل لإطارات الاستجابة المجمعة والتنقل عبر عروض البيانات بدون نسخ
- `call_li_roundtrip_8`: ترميز وفك ترميز `icode` لطلبات `CallLi` المجمعة، بالإضافة إلى التحقق من صحة المعلمات في رحلة ذهاب وعودة
- `b64url_roundtrip_64`: إنتاجية ترميز وفك ترميز base64url لملف تعريف ارتباط الجهاز (device Cookie)
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: جدولة شاملة من طرف إلى طرف لاستدعاء أحادي، واستدعاءات مجمعة متزامنة، ودفع البيانات المتدفقة من الخادم
- `cookie_i_existing`: قياس الوقت المستغرق لمسار RPC الكامل عند تثبيت الوسيط `CookieI` مع حمل ملف تعريف ارتباط جهاز (device Cookie) صالح
