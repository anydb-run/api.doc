# hix/wire

`hix` RPC இருபடி கம்பி அமைப்பு வரையறையும் பூஜ்ஜிய-நகல் ஃபிரேம் குறியீடு-விடுதல் நூலகமும்.

வாடிக்கையாளர் தொகுப்பு கோரிக்கை `CallLi` (`icode` குறியீடு) மற்றும் சேவையாளர் ஓடை பதில் ஃபிரேம் `Frame` ஆகியவற்றின் கம்பி வடிவத்தை வரையறுக்கிறது; குறியற்ற மாறும் நீள முழுஎண் LEB128 குறியீடு-விடுதல், நிலை எண் அமைப்பு மற்றும் தொகுப்பு செயலாக்க எல்லைச் சரிபார்ப்பு ஆகியவை உள்ளமைக்கப்பட்டுள்ளன.

இயக்க நேர ஒதுக்கீட்டு செயல்படுத்தல் [hix/core](https://github.com/anydb-run/api/tree/main/hix/core)-இல் காணலாம்.

## பயன்பாட்டு எடுத்துக்காட்டு

`moon.pkg`-இல் இணைக்கவும்:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

தொகுப்பு கோரிக்கைச் சரிபார்ப்பை உருவாக்கி பதில் ஃபிரேம்களைக் குறியீடு-விடுக்கவும்:

```moonbit
// விரிவாக்கத் தரவைக் கொண்ட தொகுப்பு அழைப்பை உருவாக்கி எல்லைகளைச் சரிபார்க்கவும்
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

// குறியீடு செய்து பதில் ஃபிரேம்களை ஓடையாகச் சுற்றிப் பார்க்கவும்
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## இடைமுக விவரம்

### தொகுப்பு கோரிக்கைகள் மற்றும் விரிவாக்கங்கள்

- `CallLi(id_li, func_li, arg_li, extra_li?)`: ஒரு HTTP கோரிக்கையில் உள்ளடக்கப்படும் தொகுப்பு அழைப்பு விவரம்; `icode_encode()`, `icode_decode(bytes, limit?)` மற்றும் `check(batch_limit?, max_arg_len?, max_body_len?)` அளவுரு நியமித்தல் சரிபார்ப்பை ஆதரிக்கிறது
- `CallExtra(ExtraKind, Bytes)`: முழு தொகுப்பு கோரிக்கைக்குள் இணைக்கப்படும் விரிவாக்க சுமை; புலங்கள் `kind` மற்றும் `data`
- `ExtraKind`: விரிவாக்க வகை எண்; தற்போது `CaptchaAnswer` மற்றும் `to_byte()` மாற்ற முறைகள் வழங்கப்படுகின்றன
- `EXTRA_CAPTCHA_ANSWER`: சரிபார்ப்புக் குறியீட்டுப் பதில் விரிவாக்க வகை பைட் மாறிலி
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: இயல்புநிலை ஒரு தொகுப்பு அழைப்பு மிகச்சுமை, ஒரு அளவுரு நீள மிகச்சுமை மற்றும் மொத்த கோரிக்கை உடல் மிகச்சுமை

### பதில் ஃபிரேம்கள் மற்றும் நிலை இயந்திரம்

- `Frame(call_id, state, payload)`: ஒரு RPC பதில் ஃபிரேமைக் கட்டமைப்பு; வடிவம் `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: `Bytes` ஆகக் குறியீடு செய்தல் அல்லது `@buf.ByteBuf`-க்கு நேரடியாகச் சேர்த்து எழுதுதல்
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: குறிப்பிட்ட நகர்வுப் புள்ளியிலிருந்து ஒரு ஃபிரேமை அல்லது பூஜ்ஜிய-நகல் சுமை வெட்டலை விடுதல்; அடுத்த ஃபிரேம் நகர்வுப் புள்ளியைத் திருப்பித் தருகிறது
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: அனைத்து பதில் ஃபிரேம்களையும் விடுதல் அல்லது ஃபிரேம்கள் அடிப்படையில் முன்னோக்கி அழைப்பை எடுத்துப் பார்த்தல் (முன்னோக்கி அழைப்பு `false` திருப்பினால் முன்நேர நிறுவல்)
- `State`: ஃபிரேம் நிலை எண்; `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr` ஆகியவற்றை உள்ளடக்கியது; `to_byte()`, `from_byte(b)` மற்றும் `is_terminal()` வழங்குகிறது
- `FrameError`: ஃபிரேம் விடுதல் பிழை வகை; `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` மற்றும் `message()` ஆகியவற்றை உள்ளடக்குகிறது
