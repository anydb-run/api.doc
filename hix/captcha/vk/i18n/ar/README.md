# hix/captcha/vk

خلفية تخزين عديمة الحالة لبذور رموز التحقق من النقرات تعتمد على Redis / Valkey.

تُنفِّذ خاصية `Store` الخاصة بـ [captcha](https://github.com/anydb-run/api/tree/main/captcha)، حيث تكتب البذور الست عشرية للتحديات المصدَّرة في Valkey أو Redis باستخدام مفاتيح ذات TTL، وتُنفِّذ عملية حذف ذرية أثناء التحقق لمنع إعادة التشغيل؛ وهو مناسب للخدمات متعددة المثيلات والنشر عديم الحالة على Cloudflare Workers.

للاطلاع على وسيط رموز التحقق والتغليف البروتوكولي، راجع [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha)؛ وللاطلاع على عميل Valkey، راجع [vk](https://github.com/anydb-run/api/tree/main/vk).

## مثال للاستخدام

أضف في `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

مرِّر أي مثيل عميل يُنفِّذ `@vk_client.Executor` لإنشاء وحدة التخزين وربطها بخدمة رموز التحقق:

```moonbit
// أنشئ وحدة التخزين باستخدام عميل Valkey أو عميل Peer (البادئة الافتراضية للمفتاح هي "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## وصف الواجهة

- `VkCaptchaStore(exec, prefix?)`: تنشئ وحدة تخزين لرموز التحقق تعتمد على `@vk_client.Executor`، مع بادئة مفتاح افتراضية `"cap:"`.
- `Store::put(seed, ttl_s~)`: تُنفِّذ `SET <prefix><hex_seed> 1 EX <ttl_s>` لكتابة البذور المراد التحقق منها.
- `Store::del(seed)`: تُنفِّذ `DEL <prefix><hex_seed>` لاستهلاك البذور وإرجاع ما إذا كانت موجودة أم لا؛ وتُحوَّل جميع أخطاء النقل أو البروتوكول في الطبقة السفلية إلى `StoreError`.
