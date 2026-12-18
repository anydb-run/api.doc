# hix/captcha

وسيط تحقق نقطي وتغليف بروتوكول الخطوط مخصص لواجهة برمجة تطبيقات `hix` RPC.

بعد تثبيت وسيط توجيه HTTP، يُعالج إرسال أسئلة التحقق عند `POST /captcha` تلقائيًا، وعند استدعاء `extract_captcha` داخل دالة معالجة RPC، يتم فك ترميز إحداثيات نقرات المستخدم من حمولة الطلبات المجمّعة، واستدعاء التحقق الأساسي، وفي حال الفشل أو الفقدان يُرسل سؤال جديد وإطار حالة `Captcha` تلقائيًا.

يُرجى الاطلاع على [captcha](https://github.com/anydb-run/api/tree/main/captcha) لمحرك تحقق الجسيمات الأساسي، وعلى [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk) لتخزين البذور عديم الحالة القائم على Valkey/Redis.

## أمثلة الاستخدام

الاستيراد في `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

تثبيت وسيط التحقق واستخلاصه في نقاط نهاية RPC المحمية:

```moonbit
// تهيئة مثيل التحقق الأساسي وتثبيت الوسيط (يستمع افتراضيًا إلى POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// استدعاء المستخلص داخل واجهات RPC التي تتطلب تحققًا بشريًا
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## وصف الواجهات

### الوسيط والمستخلص

- `DEFAULT_CAPTCHA_PATH`: مسار توجيه توليد التحدي الافتراضي `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: الحد الأقصى لبايتات حمولة إجابة النقر الموسَّعة
- `CaptchaLayer(cap, path?)`: ينفذ `@srv.Layer`، ويعترض `POST <path>` ليعيد تحديًا مرمزًا بـ `icode` ويضبط `Cache-Control: no-store`، مع حقن الواجهة الخلفية للتحقق في RPC المُتبَعة
- `Captcha()`: نوع علامة مرور التحقق
- `extract_captcha(ctx)`: يفك ترميز إجابة النقر من `ctx.captcha_answer()` ويتحقق منها (يتم التحقق مرة واحدة فقط ضمن الدفعة نفسها)؛ وفي حال الفقدان أو فشل التحقق يُنشأ تحدٍّ جديد ويُطلَق `Status(Captcha, ...)` مع حمولة مرمَّزة

### بروتوكول الخطوط ومساعدات الترميز

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: نوع تغليف لبذرة تحقق ثابتة الطول (16 بايت)
- `WireKind` / `WireRound` / `WireChallenge`: هياكل بروتوكول الخطوط للتحدي المتوافقة مع `Captcha.hix` في الواجهة الأمامية، وتدعم `icode_encode()` و`icode_decode(bytes, limit?)`
- `ClickAnswer`: هيكل الإجابة المرسلة من الواجهة الأمامية، ويتضمن `seed` ومصفوفة إحداثيات `clicks`
- `encode_challenge(ch)`: يحول `@captcha.Challenge` إلى `WireChallenge` ويرمزه إلى بايتات
- `decode_click_answer(bytes)`: يفك ترميز إجابة العميل ويعيد `(seed, Array[@captcha.Click])`
