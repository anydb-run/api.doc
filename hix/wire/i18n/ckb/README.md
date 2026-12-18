# hix/wire

`hix` پێناسەی پرۆتۆکۆڵی هێڵی بایناریی RPC و کتێبخانەی کۆدکردن/کۆدشکاندنی فریمی بێ‌کۆپیکردن.

شێوەی هێڵی داواکارییە کۆمەڵەییەکانی کڕیار `CallLi` (بە کۆدکردنی `icode`) و فریمی وەڵامی ڕەوتی لای خزمەتگوزار `Frame` پێناسە دەکات؛ ناوێک کۆدکردن و کۆدشکاندنی ژمارەی بێ‌نیشان و درێژایی گۆڕاوی LEB128، نەخشاندنی هەڵبژاردەی دۆخ و پشکنینی سنووری کۆمەڵەکردن هەیە.

جێبەجێکردنی ڕان‌تایم لە [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) بەدەست دێت.

## نموونەی بەکارهێنان

لە `moon.pkg` دا هێنە ناوەوە:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

داواکارییە کۆمەڵەییەکان دروست بکە، پشکنینی بکە و فریمی وەڵام کۆد بکە/کۆدشکێنەوە:

```moonbit
// بانگکردنی کۆمەڵەیی لەگەڵ داتای فراوانکراو دروست بکە و سنوورەکان بپشکنە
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

// کۆد بکە و بە شێوەی ڕەوت فریمەکانی وەڵام بپشکنە
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## ڕوونکردنەوەی ڕووکارەکان

### داواکارییە کۆمەڵەییەکان و فراوانکردنەکان

- `CallLi(id_li, func_li, arg_li, extra_li?)`: وەسفکردنی بانگکردنە کۆمەڵەییەکانی لە داواکارییەکی تاکەی HTTP هەڵدەگرێت؛ پشتگیری لە پشکنینی دروستیی پارامەتەرەکانی `icode_encode()`، `icode_decode(bytes, limit?)` و `check(batch_limit?, max_arg_len?, max_body_len?)` دەکات
- `CallExtra(ExtraKind, Bytes)`: بارگای فراوانکراوی پاشکۆکراو بەسەر هەموو داواکارییەکانی کۆمەڵەکەدا؛ مەیدانەکانی `kind` و `data` ـن
- `ExtraKind`: هەڵبژاردەی جۆرەکانی فراوانکردن؛ لە ئێستادا `CaptchaAnswer` و ڕێگای گۆڕینی `to_byte()` پێشکەش دەکات
- `EXTRA_CAPTCHA_ANSWER`: نرخی بایتی جۆری فراوانکردنی وەڵامی کۆدپشکنین
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: سنووری زۆرینەی بنەڕەتی بانگکردنەکانی هەر کۆمەڵەیەک، سنووری زۆرینەی درێژی هەر پارامەتەرێک و سنووری زۆرینەی جەستەی داواکاریی گشتی

### فریمەکانی وەڵام و ماشێنی دۆخ

- `Frame(call_id, state, payload)`: پێکهاتەی فریمی تاکەی وەڵامی RPC؛ شێوەکەی `varint(call_id) | state(1B) | varint(len) | payload` ـە
- `Frame::encode()` / `Frame::encode_into(buf)`: بە `Bytes` کۆد دەکات یان ڕاستەوخۆ لە `@buf.ByteBuf` دا زیاد دەکات
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: لە ئۆفستێکی دیاریکراو فریمێکی تاک کۆد دەشکێنێت یان بڕگەیەکی بێ‌کۆپیکردنی بارگاکە دەهێنێتەوە؛ ئۆفستی فریمی داهاتوو دەگەڕێنێتەوە
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: هەموو فریمەکانی وەڵام کۆد دەشکێنێت یان بە پێی هەر فریمێک بە کۆڵبەکەر دەیانپشکنێت (کاتێک کۆڵبەکەر `false` دەگەڕێنێتەوە، پرۆسەکە زوو کۆتایی دێت)
- `State`: هەڵبژاردەی دۆخەکانی فریم؛ `Ok`، `StreamItem`، `StreamEnd`، `Err`، `Captcha`، `NeedSignin`، `NoPermission`، `RateLimit`، `Timeout`، `MissFunc`، `ArgsInvalid`، `BatchLimit`، `Internal` و `MiddlewareErr` لەخۆ دەگرێت؛ ڕێگاکانی `to_byte()`، `from_byte(b)` و `is_terminal()` پێشکەش دەکات
- `FrameError`: جۆری هەڵەی کۆدشکاندنی فریم؛ `Truncated`، `Overflow`، `NonMinimalVarint`، `BadState(Byte)` و `message()` لەخۆ دەگرێت
