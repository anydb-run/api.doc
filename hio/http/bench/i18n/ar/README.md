# http/bench

مجموعة اختبارات مرجعية دقيقة لمكوّنات بروتوكول HTTP الأساسية وخطوط البرمجيات الوسيطة وخدمات HTTP/1.1 ذات خطوط الأنابيب، لقياس زمن تحليل رؤوس الطلبات وتوجيه التوزيع ومعالجة اتصالات أنابيب الذاكرة.

تشمل [http/base](https://github.com/anydb-run/api/tree/main/http/base) و[http/srv](https://github.com/anydb-run/api/tree/main/http/srv) و[http/mw](https://github.com/anydb-run/api/tree/main/http/mw) و[http/h1](https://github.com/anydb-run/api/tree/main/http/h1)، وللمقارنة الفعلية عبر TCP في حلقة مغلقة، راجع [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## طريقة التشغيل

تشغيل الاختبارات المرجعية الدقيقة لـ HTTP على مستوى الذاكرة في بيئة Native أو Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

تشغيل الاختبارات المرجعية الدقيقة لـ Native وWasm-GC مع اختبار المقارنة عبر TCP في حلقة مغلقة بنقرة واحدة:

```bash
bun ./http/bench/script/run.js
```

## بنود التقييم

- `headers_get_set_64`: عمليات الاستعلام والإعداد والحذف غير الحساسة لحالة الأحرف على `Headers`
- `cookie_get_multi_64`: استخراج حقل محدد من رأس طلب `Cookie` متعدد أزواج المفتاح والقيمة باستخدام `@base.cookie_get`
- `router_mw_put_16`: توجيه طلب `PUT` عبر مكدس البرمجيات الوسيطة `Cors` و`RealIp` و`TraceLog` في `Router`
- `h1_pipe_get_20` / `h1_pipe_put_10`: معالجة طلبات HTTP/1.1 بخطوط أنابيب من نوع `GET` و`PUT` عبر `@h1.serve_conn` على أنابيب الذاكرة
