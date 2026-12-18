# hix/cookie

وسيط غير مرتبط بالحالة لإصدار جهاز Cookie (الاسم الافتراضي `i`)، التجديد التلقائي، واستخراج هوية المستخدم غير المتزامن.

يُرمَّز كل معرّف جهاز من 16 بايت من عشوائية التشفير و3 بايتات لعدد أيام الإصدار إلى سلسلة base64url من 26 حرفًا. عند أول زيارة، يُصدَر تلقائيًا Cookie طويل العمر بخاصية `HttpOnly`؛ وبعد بلوغ فترة التجديد، يُجدَّد تلقائيًا بشكل متدرّج، مع دعم التحميل الكسول لمعرّف جلسة المستخدم عند الحاجة.

إذا أردتَ استخراج النطاق القيد السجل (eTLD+1) تلقائيًا بناءً على قائمة البادئات العامة لمشاركة Cookie عبر النطاقات الفرعية، فاقرن ذلك بـ [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## مثال الاستخدام

استيراد في `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

تكوين الوسيط واستخراج هوية الجهاز والمستخدم في دالة معالجة RPC:

```moonbit
// بناء وسيط مع مستدعى استعلام هوية المستخدم
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // إرجاع 0UL يعني زائر، والقيمة غير الصفرية تعني معرّف مستخدم مسجّل
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// استخراج عند الحاجة في دالة معالجة RPC (تُخزَّن النتائج مؤقتًا تلقائيًا ضمن الدفعة نفسها)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## وصف الواجهات

### الوسيط واستراتيجية النطاق

- `CookieI()`: بناء وسيط Cookie افتراضي للأجهزة (الاسم `"i"`، النطاق الحالي فقط، تجديد افتراضي كل 12 يومًا)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: بناء وتثبيت مستدعى تحليل هوية المستخدم غير المتزامن؛ الدالة الثانية تستقبل `@srv.Request` بشكل إضافي
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: تعيين اسم Cookie، استراتيجية النطاق، خاصية `Secure`، وما إذا كان يُعتمد على `X-Forwarded-Host`
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: ضبط فترة التجديد ومصدر الساعة
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: تعيين أو استبدال محلّل هوية المستخدم غير المتزامن لملفّ موجود
- `CookieI::wrap(next)`: تنفيذ `@srv.Layer`، حقن معرّف الجهاز ومستدعى الاستعلام في خصائص الطلب وكتابة `Set-Cookie` عند الحاجة
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: تعريف استراتيجية `Domain` من نوع Host-Only أو نطاق ثابت أو تحليل مخصص

### استخراج الهوية وأنواع البيانات

- `extract_device(ctx)`: استخراج `DeviceId` للدفعة الحالية، وإنشاء معرّف جديد مؤقت إذا لم يكن الوسيط مثبّتًا
- `extract_guest_uid(ctx)`: استدعاء مستدعى الاستعلام المُعدّ لاستخراج `GuestUid` (ويعادل `0` عند عدم تسجيل الدخول)، مع مشاركة مخزن الدفعة مع `extract_uid`
- `extract_uid(ctx)`: استخراج `Uid` للمستخدم المسجّل، وإثارة خطأ حالة `NeedSignin` إذا أعاد الاستعلام `0`
- `DeviceId`: يُوفّر `to_bytes()`، `to_base64()` (مفتاح توجيه من 22 حرفًا)، `is_new()` و`is_renewed()`
- `Uid` / `GuestUid`: أنواع غلاف هوية المستخدم، للحصول على معرّف `UInt64` عبر `val()`
- `CookieError`: خطأ التحقق من التهيئة، يتضمن `BadDomain`، `BadName` و`message()`

### الترميز ودوال الثوابت المساعدة

- `b64url_encode(data)` / `b64url_decode(str)`: ترميز وفكّ ترميز base64url بدون وسادة
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: دوال مساعدة لتطبيع النطاق والتحقق من الصيغة
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: ثوابت اسم Cookie الافتراضي، فترة التجديد الافتراضية بالثواني، عدد بايتات معرّف الجهاز، وحدّ الصلاحية الأقصى
