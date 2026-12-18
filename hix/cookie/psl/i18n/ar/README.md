# hix/cookie/psl

امتداد لتحليل المجال القابل للتسجيل وسياسة مجال الكوكي بناءً على قائمة البادئات العامة.

يستخرج البادئات العامة متعددة المستويات باستخدام قاعدة بيانات مدمجة ويتحقق من المنافذ والرموز غير الصالحة، ويوفّر سياسة `CookieDomain` لمشاركة الكوكيز تلقائيًا عبر النطاقات الفرعية في [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## مثال على الاستخدام

الاستيراد في `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

استخراج المجال القابل للتسجيل تلقائيًا من الطلب ومشاركة كوكيز الجهاز:

```moonbit
// تعيين مجال الكوكي لـ api.example.com.cn تلقائيًا إلى example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// تحليل وفحص المجال القابل للتسجيل بشكل مستقل
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## وصف الواجهات

- `auto_tld()`: يُرجع سياسة `@cookie.CookieDomain` تُحسب فيها المجال القابل للتسجيل eTLD+1 ديناميكيًا بناءً على مجال الطلب، مع التراجع إلى Host-Only عند مواجهة نطاق بشارة واحدة أو عنوان IP أو بادئة عامة بحتة
- `fixed(domain)`: يتحقق مما إذا كان المدخل مجالًا قابلًا للتسجيل صالحًا وغير بادئة عامة، فبمجرد النجاح يُنشئ سياسة `@cookie.CookieDomain` ثابتة، وإلا يُرمي `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: يحلل eTLD+1 المقابل لاسم المضيف المُعَظَّم (إزالة المنفذ والنقطة النهائية وتحويل الأحرف إلى صغيرة)، ويُرجع `None` إذا كان المدخل عنوان IP أو localhost أو بادئة عامة بحتة أو غير صالح نحويًا
