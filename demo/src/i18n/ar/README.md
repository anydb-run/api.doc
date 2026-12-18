# demo/app

حزمة تجميع المسارات الأساسية للتطبيق التجريبي متعدد الأهداف المتكامل، تدعم التشغيل على Native وCloudflare Workers.

تدمج خدمات RPC الخاصة بـ `/todo` و`/probe` الناتجة عن مولِّد الأكواد، ونقطة فحص الحالة `/health`، وتحقق CAPTCHA بالنقر، وملفات تعريف الارتباط الخاصة بالجهاز، وتحديد حجم طلبات الجسم، وCORS، وتحليل عنوان IP الحقيقي، والبرمجيات الوسيطة لتسجيل تتبع الروابط.

راجع [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) و[demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) للاطلاع على تعريفات الواجهات التجريبية، و[demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) للاطلاع على الأكواد المولَّدة.

## أمثلة على الاستخدام

أضفها في `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

أنشئ خدمة المسارات وأرفقها بخادم HTTP المضيف:

```moonbit
// أنشئ مثيل الخدمة باستخدام مخزن CAPTCHA الافتراضي في الذاكرة
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// أو مرر صراحةً مخزن CAPTCHA مخصصًا (مثل @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

شغّل اختبارات التكامل الشاملة للتحقق من فحص الحالة، وCAPTCHA، وRPC الدفعي، والدفع المتدفق، وواجهة الاستكشاف:

```bash
moon test demo/app
```

## شرح الواجهات

- `DEFAULT_BODY_LIMIT`: الحد الأقصى الافتراضي لحجم طلبات الجسم بالبايت، ومثبّت عند 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: تنشئ `@srv.Service` كاملة باستخدام مخزن CAPTCHA في الذاكرة، وتولَّد قيمة ملح عشوائية تلقائيًا إذا لم تُقدَّم قيمة ملح ذات طول صالح
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: تنشئ خدمة مسارات باستخدام أي خلفية تخزين تنفّذ `@captcha.Store`، وتُرفق بالترتيب فحص الحالة، ومسارات RPC المولَّدة، و`CaptchaLayer`، و`CookieI`، و`BodyLimit`، و`Cors`، و`RealIp`، و`TraceLog`
- `reset_demo_state()`: تعيد تعيين حالة تخزين المهام المجدولة في الذاكرة الخاصة بالتطبيق التجريبي (للعزل أثناء الاختبار)
