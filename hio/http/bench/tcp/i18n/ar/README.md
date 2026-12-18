# http/bench/tcp

معيار مرجعي لمقارنة إنتاجية خادم TCP عبر HTTP/1.1 على الشبكة المحلية (Loopback)، حيث يقارن أداء الخادم المطوَّر داخليًا [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) مع الخادم الرسمي `moonbitlang/core/async/http` تحت اختبار ضغط متزامن على نفس حلقة الـ Loopback المحلية.

للمعايير الدقيقة على مستوى الذاكرة، راجع [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## طريقة التشغيل

يدعم هذا المعيار هدف Native فقط، ويمكن تشغيله مباشرةً أو عبر سكربت التجميع لطباعة مقارنة الإنتاجية:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## بنود التقييم

- `tcp_get_c1_300`: طلبات متتالية لـ `GET /health` عبر اتصال دائم واحد
- `tcp_get_c16_1600`: طلبات `GET /health` عبر اتصالات دائمة متعددة ومتزامنة
- `tcp_put128_c16_1600`: طلبات صدى `PUT /echo` بحمولة 128 بايت عبر اتصالات دائمة متعددة ومتزامنة
