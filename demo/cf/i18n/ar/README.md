# demo/cf

مثال طرف خلفي قائم على [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) لتشغيل واجهات RPC الثنائية وواجهات التحقق من الرمز على Cloudflare Workers Wasm-GC، مع استكشاف عقد PostgreSQL وValkey عبر `cloudflare:sockets` (دون استضافة ملفات ثابتة).

تُدخَل الطلبات الديناميكية إلى كوروتينات MoonBit عبر جسر استدعاءات غير JSPI، مما يتيح توجيه الأعمال مطابقًا للدخول الأصلي وتبديل الأعطال متعدد العقد.

للتصحيح المشترك للواجهة الأمامية (مثل `Captcha.hix`)، شغّل `bun dev` في `~/rs/any/webc` مع `bun demo/cf/dev.js` الذي يستمع افتراضيًا إلى المنفذ `18762`.

## البنية وإعادة الاستخدام

- مكتبة تكييف المجسات متعددة الأهداف [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): تغلّف تحليل `PG_URL` و`VK_URL` ومنطق اكتشاف عدة عقد، وتتشاركها مع هذا المثال و[demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- طبقة ربط نقطة الدخول [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): تسجّل عند تهيئة الوحدة `@cf_sock.init_cf_sockets()` و`@demo_db.register()` ومصنع التوجيه، وتُصدّر إلى المضيف `cf_on` و`http_start`
- نقطة دخول جسر المقابس [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): تُثبَّت `cloudflare:sockets` فوق جسر HTTP خالص، ويُعيد [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) توجيه الطلبات مباشرةً إلى طبقة الجسر.
- السكربتات العامة ومساعدات الاختبار: يتولى [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) ترميز وفكّ ترميز الإطارات الثنائية وتحليل معرفات الدوال، ويجمّع [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) دليل تشغيل `workerd`، ويوفّر [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) خدمة محاكاة محلية

## تحسين الأداء والحجم

- تعليمات SIMD128 المضمَّنة داخليًا: يُفعِّل [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) وحدة [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) في هدفي `wasm` و`wasm-gc`، مع تسريع استرجاع بايتات المخزن المؤقت عبر تعليمات متجهات `@simd`
- إعدادات مسبقة موحَّدة للتحسين: تحافظ [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) و[tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) على مجموعة الميزات المدعومة في Cloudflare Workers، ويُفعَّلها افتراضيًا [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) و[wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js)
- موازنة بين التقطيع في الإصدار والتصحيح: يُفعِّل بناء الإصدار `--closed-world` و`--type-finalizing` و`--type-merging` و`--optimize-casts` و`--gufa-optimizing` و`-Oz` و`--strip-*` لإزالة أقسام التصحيح؛ بينما يستخدم بناء التصحيح `-O1 -g` للاحتفاظ برموز التصحيح، ويدعم السكربت التغطية على مستوى التحسين عبر `--opt`
- تحسين السلاسل النصية في مرحلة الربط: يُفعِّل [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) خيارَي `use-js-builtin-string` و`imported-string-constants`، مع `wasm_esm_integration_builtins` لتقليص حجم جسور السلاسل النصية

## توضيحات الإعداد

- اسم Worker المستهدف: يُصدَّر `CF_NAME` من ملف `demo/cf/conf/cf/CF.js` المحلي، أو يُستبدل عبر متغير البيئة `CF_WORKER_NAME`؛ وعند عدم إعداده يُرجع إلى [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- بيانات اعتماد الواجهة: يُصدَّر `CF_TOKEN` و`CF_ID` من `~/.config/token/cf.js`
- استكشاف قاعدة البيانات والتخزين المؤقت: عيّن `PG_URL` و`VK_URL` في ملف `demo/cf/conf/cf/env.js` أو عبر متغيرات البيئة، مع فصل العقد المتكافئة المتعددة بفاصلة إنجليزية، وسيتم التعرف عليها كـ `secret_text` لتحميلها وربطها عبر [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js)

```sh
# مثال على سلسلة اتصال متعددة العقد
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## التشغيل والنشر

```sh
# تشغيل الاختبارات من الطرف إلى الطرف التي تغطي demo/native وdemo/cf (للتحقق من SIMD128 وRPC والتحقق من الرمز وتبديل الأعطال)
bun test ./demo/test.js

# تشغيل خدمة التطوير المحلية workerd (تستمع افتراضيًا إلى http://127.0.0.1:18762)
bun demo/cf/dev.js

# تجميع المخرجات بمستويي التحسين Debug وRelease على التوالي
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# حزم التحسينات ورفعها ونشرها على Cloudflare Workers ثم تشغيل التحقق المباشر
bun demo/cf/dist.js
```
