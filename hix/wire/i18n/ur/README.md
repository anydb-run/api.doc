# hix/wire

`hix` RPC بائنری لائن پروٹوکول کی تعریف اور زیرو-کاپی فریم انکوڈ/ڈیکوڈ لائبریری۔

کلائنٹ کی بچہ وار درخواست `CallLi` (`icode` انکوڈنگ) اور سرور کی اسٹریمنگ جوابی فریم `Frame` کی لائن فارمیٹ متعین کرتی ہے؛ اس میں بے نشانات متغیر طول عدد LEB128 انکوڈ/ڈیکوڈ، اسٹیٹ ایانم میپنگ اور بچہ وار حدود کی جانچ شامل ہے۔

رن ٹائم شیڈولنگ نفاذ کے لیے [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) دیکھیں۔

## استعمال کی مثال

`moon.pkg` میں درآمد کریں:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

بچہ وار درخواست تیار کریں، حدود کی جانچ کریں اور جوابی فریمز کو انکوڈ/ڈیکوڈ کریں:

```moonbit
// توسیعی ڈیٹا والی بچہ وار کال تیار کریں اور حدود کی جانچ کریں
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

// جوابی فریمز کو انکوڈ کریں اور اسٹریمنگ انداز میں عبور کریں
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## انٹرفیس کی وضاحت

### بچہ وار درخواستیں اور توسیعات

- `CallLi(id_li, func_li, arg_li, extra_li?)`: ایک ہی HTTP درخواست میں شامل بچہ وار کال کی تفصیل؛ `icode_encode()`، `icode_decode(bytes, limit?)` اور `check(batch_limit?, max_arg_len?, max_body_len?)` کے ذریعے پیرامیٹرز کی قانونیت کی جانچ کی حمایت کرتی ہے
- `CallExtra(ExtraKind, Bytes)`: پورے بچہ وار درخواست کے ساتھ منسلک توسیعی پیلوڈ؛ فیلڈز `kind` اور `data` ہیں
- `ExtraKind`: توسیعی قسموں کا ایانم؛ فی الحال `CaptchaAnswer` اور `to_byte()` تبدیلی کا طریقہ فراہم کرتا ہے
- `EXTRA_CAPTCHA_ANSWER`: کیپچا جواب کی توسیعی قسم کا بایتی مستقل
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: فی بچہ کال کی ڈیفالٹ حد، فی پیرامیٹر طوالت کی ڈیفالٹ حد اور کل درخواست باڈی کی ڈیفالٹ حد

### جوابی فریمز اور اسٹیٹ مشین

- `Frame(call_id, state, payload)`: ایک RPC جوابی فریم کی ساخت؛ فارمیٹ: `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: انکوڈ کرکے `Bytes` بناتا ہے یا براہِ راست `@buf.ByteBuf` میں شامل کرتا ہے
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: مقررہ آف سیٹ سے ایک فریم ڈیکوڈ کرتا ہے یا زیرو-کاپی پیلوڈ سلائس واپس کرتا ہے، اگلی فریم کا آف سیٹ دیتا ہے
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: تمام جوابی فریمز ڈیکوڈ کرتا ہے یا فریم بہ فریم کال بیک کے ذریعے عبور کرتا ہے (اگر کال بیک `false` واپس کرے تو عمل فوراً ختم)
- `State`: فریم اسٹیٹ ایانم، جس میں `Ok`، `StreamItem`، `StreamEnd`، `Err`، `Captcha`، `NeedSignin`، `NoPermission`، `RateLimit`، `Timeout`، `MissFunc`، `ArgsInvalid`، `BatchLimit`، `Internal` اور `MiddlewareErr` شامل ہیں؛ `to_byte()`، `from_byte(b)` اور `is_terminal()` فراہم کرتا ہے
- `FrameError`: فریم ڈیکوڈنگ کی غلطی کی قسم؛ `Truncated`، `Overflow`، `NonMinimalVarint`، `BadState(Byte)` اور `message()` شامل ہیں
