# hix/wire

`hix` RPC ද්විමාන රේඛා ප්‍රොටෝකෝල අර්ථ දැක්වීම සහ ශූන්‍ය-පිටපත් ෆ්‍රේම් කේතන/විකේතන පුස්තකාලය.

ක්ලයන්ට් සමූහ ඉල්ලීම් `CallLi` (`icode` කේතනය) සහ සර්වර් ප්‍රවාහාත්මක ප්‍රතිචාර ෆ්‍රේම් `Frame` සඳහා රේඛා ආකෘති අර්ථ දක්වයි; අන්තර්නිර්මිත අසල්ඛිත විචල්‍ය-දිග පූර්ණ සංඛ්‍යා LEB128 කේතන/විකේතන, තත්ත්ව සංඥා සිතියම්කරණය සහ සමූහකරණ සීමා පරීක්ෂාව.

ක්‍රියාකාරී කාල සූත්‍රීකරණ ක්‍රියාන්විතය [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) හි දැක්වේ.

## භාවිත නිදර්ශන

`moon.pkg` තුළ ඇතුළත් කරන්න:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

සමූහ ඉල්ලීම් පරීක්ෂාව ගොඩනඟා ප්‍රතිචාර ෆ්‍රේම් කේතන/විකේතනය කරන්න:

```moonbit
// විස්තාරිත දත්ත ඇතුළත් සමූහ කැඳවීමක් ගොඩනඟා සීමා පරීක්ෂා කරන්න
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

// කේතනය කර ප්‍රතිචාර ෆ්‍රේම් ප්‍රවාහාත්මකව සංචරණය කරන්න
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## අතුරුමුහුණත් විස්තර

### සමූහ ඉල්ලීම් සහ විස්තාරණ

- `CallLi(id_li, func_li, arg_li, extra_li?)`: එක් HTTP ඉල්ලීමක් හරහා ගෙන යන සමූහ කැඳවීම් විස්තරයකි; `icode_encode()`, `icode_decode(bytes, limit?)` සහ `check(batch_limit?, max_arg_len?, max_body_len?)` මඟින් පරාමිති වලංගුතා පරීක්ෂාව සපයයි.
- `CallExtra(ExtraKind, Bytes)`: මුළු සමූහ ඉල්ලීමටම අමතරව සම්බන්ධ කරන විස්තාරිත ප්‍රයෝජන දත්තයකි; `kind` සහ `data` ක්ෂේත්‍ර ඇතුළත් වේ.
- `ExtraKind`: විස්තාරණ වර්ග සංඥා සංග්‍රහයකි; වර්තමානයේ `CaptchaAnswer` සහ `to_byte()` පරිවර්තන ක්‍රම සපයයි.
- `EXTRA_CAPTCHA_ANSWER`: කැප්චා පිළිතුරු විස්තාරණ වර්ගයේ බයිට් නියතය.
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: පෙරනිමි එක් සමූහ කැඳවීමක උපරිම සීමාව, එක් පරාමිතියක උපරිම දිග සහ සමස්ත ඉල්ලීම් ශරීරයේ උපරිම දිග.

### ප්‍රතිචාර ෆ්‍රේම් සහ තත්ත්ව යන්ත්‍ර

- `Frame(call_id, state, payload)`: එක් RPC ප්‍රතිචාර ෆ්‍රේම් ව්‍යුහයකි; ආකෘතිය `varint(call_id) | state(1B) | varint(len) | payload` වේ.
- `Frame::encode()` / `Frame::encode_into(buf)`: `Bytes` ලෙස කේතනය කරයි හෝ `@buf.ByteBuf` තුළට කෙළින්ම එක් කරයි.
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: දක්වා ඇති විස්ථාපනයෙන් එක් ෆ්‍රේම් එකක් විකේතනය කරයි හෝ ශූන්‍ය-පිටපත් ප්‍රයෝජන දත්ත කැබැල්ලක් ලබා දෙයි; ඊළඟ ෆ්‍රේම් එකේ විස්ථාපනය ආපසු ලබා දෙයි.
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: සියලු ප්‍රතිචාර ෆ්‍රේම් විකේතනය කරයි හෝ ෆ්‍රේම් අනුව කැල්බැක් කිරීමෙන් සංචරණය කරයි (කැල්බැක් එක `false` ආපසු ලබා දුන් විට කලින්ම අවසන් වේ).
- `State`: ෆ්‍රේම් තත්ත්ව සංඥා සංග්‍රහයකි; `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr` ඇතුළත් වන අතර `to_byte()`, `from_byte(b)` සහ `is_terminal()` සපයයි.
- `FrameError`: ෆ්‍රේම් විකේතන දෝෂ වර්ගයකි; `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` සහ `message()` ඇතුළත් වේ.
