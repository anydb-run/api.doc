# hix/wire

تعریف پروتکل خطی باینری RPC `hix` و کتابخانهٔ کدگذاری/کدگشایی فریم‌های بدون کپی.

فرمت خطی درخواست‌های دسته‌ای سمت کلاینت `CallLi` (با کدگذاری `icode`) و فریم‌های پاسخ جریان‌ای سمت سرور `Frame` را تعریف می‌کند؛ همچنین کدگذاری/کدگشایی اعداد صحیح بدون علامت متغیرطول LEB128، نگاشت تعدادگذاری وضعیت‌ها و اعتبارسنجی مرزهای پردازش دسته‌ای را به‌صورت داخلی در نظر می‌گیرد.

پیاده‌سازی زمان‌بندی در زمان اجرا را در [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) ببینید.

## نمونه استفاده

در `moon.pkg` وارد کنید:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

درخواست دسته‌ای را بسازید، اعتبارسنجی کنید و فریم‌های پاسخ را کدگذاری/کدگشایی کنید:

```moonbit
// ساخت فراخوانی دسته‌ای همراه با داده‌های افزوده و اعتبارسنجی مرزها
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

// کدگذاری و پیمایش جریان‌ای فریم‌های پاسخ
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## توضیحات رابط

### درخواست‌های دسته‌ای و افزونه‌ها

- `CallLi(id_li, func_li, arg_li, extra_li?)`: توصیف فراخوانی‌های دسته‌ای که در یک درخواست HTTP حمل می‌شوند؛ اعتبارسنجی پارامترها با `icode_encode()`، `icode_decode(bytes, limit?)` و `check(batch_limit?, max_arg_len?, max_body_len?)` پشتیبانی می‌شود.
- `CallExtra(ExtraKind, Bytes)`: بار افزوده‌ای که به کل درخواست دسته‌ای الحاق می‌شود و دارای فیلدهای `kind` و `data` است.
- `ExtraKind`: تعدادگذاری نوع‌های افزونه؛ در حال حاضر `CaptchaAnswer` و روش تبدیل `to_byte()` را ارائه می‌دهد.
- `EXTRA_CAPTCHA_ANSWER`: ثابت بایتی نوع افزونهٔ پاسخ کپچا.
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: به‌ترتیب حداکثر فراخوانی‌های هر دسته، حداکثر طول هر پارامتر و حداکثر اندازهٔ کل بدنهٔ درخواست را مشخص می‌کنند.

### فریم‌های پاسخ و ماشین حالت

- `Frame(call_id, state, payload)`: ساختار یک فریم پاسخ RPC؛ فرمت آن `varint(call_id) | state(1B) | varint(len) | payload` است.
- `Frame::encode()` / `Frame::encode_into(buf)`: فریم را به `Bytes` کدگذاری می‌کند یا مستقیماً به `@buf.ByteBuf` می‌افزاید.
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: از محل مشخص‌شده یک فریم را کدگشایی می‌کند یا برشی بدون کپی از بار مفید ایجاد می‌کند و موقعیت شروع فریم بعدی را برمی‌گرداند.
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: تمام فریم‌های پاسخ را کدگشایی می‌کند یا آن‌ها را یکی‌یکی با فراخوانی تابع پیمایش می‌کند (اگر تابع فراخوانی `false` برگرداند، پیمایش زودتر متوقف می‌شود).
- `State`: تعدادگذاری وضعیت‌های فریم؛ شامل `Ok`، `StreamItem`، `StreamEnd`، `Err`، `Captcha`، `NeedSignin`، `NoPermission`، `RateLimit`، `Timeout`، `MissFunc`، `ArgsInvalid`، `BatchLimit`، `Internal` و `MiddlewareErr` است و روش‌های `to_byte()`، `from_byte(b)` و `is_terminal()` را ارائه می‌دهد.
- `FrameError`: انواع خطاهای کدگشایی فریم؛ شامل `Truncated`، `Overflow`، `NonMinimalVarint`، `BadState(Byte)` و `message()` است.
