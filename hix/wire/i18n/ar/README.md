# hix/wire

مكتبة تعريف بروتوكول الخط الثنائي لـ RPC في `hix` وترميز وفكّ ترميز الإطارات بدون نسخ.

يُعرّف تنسيق الخط لطلبات العميل المجمّعة `CallLi` (بترميز `icode`) وإطارات الاستجابة المتدفقة من الخادم `Frame`، مع ترميز وفكّ ترميز مدمج للأعداد الصحيحة غير الموقّعة متغيرة الطول LEB128 ورسم خرائط لتعدادات الحالة والتحقق من حدود المعالجة المجمّعة.

يُرجى الاطلاع على [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) لمعرفة تفاصيل تنفيذ جدولة وقت التشغيل.

## أمثلة على الاستخدام

الاستيراد في `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

أنشئ طلبات مجمّعة مع التحقق ورمّز/فكّ ترميز إطارات الاستجابة:

```moonbit
// إنشاء استدعاء مجمّع يتضمن بيانات إضافية والتحقق من الحدود
let batch = @wire.CallLi(
  [1U],
  [7U],
  [b"\xaa\xbb"],
  extra_li=[@wire.CallExtra(CaptchaAnswer, b"ans")],
)
if batch.check() is None {
  let req_bytes = batch.icode_encode()
  let decoded_req = @wire.CallLi::icode_decode(req_bytes)
  ignore(decoded_req)
}

// ترميز إطارات الاستجابة وتصفحها بشكل متدفق
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## وصف الواجهات

### الطلبات المجمّعة والإضافات

- `CallLi(id_li, func_li, arg_li, extra_li?)`: وصف استدعاءات مجمّعة تُرسل ضمن طلب HTTP واحد، مع دعم التحقق من صحة المعلمات عبر `icode_encode()` و`icode_decode(bytes, limit?)` و`check(batch_limit?, max_arg_len?, max_body_len?)`.
- `CallExtra(ExtraKind, Bytes)`: حمولة إضافية تُلحق بالطلب المجمّع بأكمله، وتتضمن الحقلين `kind` و`data`.
- `ExtraKind`: تعداد لأنواع الإضافات، ويوفّر حاليًا `CaptchaAnswer` وطريقة التحويل `to_byte()`.
- `EXTRA_CAPTCHA_ANSWER`: ثابت بايتي لنوع إضافة إجابة رمز التحقق.
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: الحدود الافتراضية لحدّ كل دفعة استدعاء والحدّ الأقصى لطول الوسيط والحدّ الأقصى لحجم جسم الطلب الإجمالي.

### إطارات الاستجابة وآلة الحالة

- `Frame(call_id, state, payload)`: بنية إطار استجابة RPC واحد، بالتنسيق `varint(call_id) | state(1B) | varint(len) | payload`.
- `Frame::encode()` / `Frame::encode_into(buf)`: يرمّز الإطار إلى `Bytes` أو يضيفه مباشرةً إلى `@buf.ByteBuf`.
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: يفكّ ترميز إطار واحد بدءًا من الإزاحة المحددة أو شريحة حمولة بدون نسخ، ويعيد إزاحة الإطار التالي.
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: يفكّ ترميز جميع إطارات الاستجابة أو يتصفّحها عبر استدعاء عودي لكل إطار (يتوقّف مبكرًا إذا أرجع الاستدعاء العودي `false`).
- `State`: تعداد لحالات الإطار، ويشمل `Ok` و`StreamItem` و`StreamEnd` و`Err` و`Captcha` و`NeedSignin` و`NoPermission` و`RateLimit` و`Timeout` و`MissFunc` و`ArgsInvalid` و`BatchLimit` و`Internal` و`MiddlewareErr`، مع توفير `to_byte()` و`from_byte(b)` و`is_terminal()`.
- `FrameError`: نوع أخطاء فكّ ترميز الإطارات، ويشمل `Truncated` و`Overflow` و`NonMinimalVarint` و`BadState(Byte)` و`message()`.
