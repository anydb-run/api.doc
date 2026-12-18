# hix/wire

`hix` RPC ဘိုင်နာရီလိုင်းပရိုတိုကော သတ်မှတ်ချက်နှင့် ဇီရိုးကော်ပီ ဖရိမ် အင်ကုဒ်/ဒီကုဒ်လုပ်သည့် လိုင်ဘရာရီ။

ကလိုင်းန့်ဘက်မှ အစုလိုက်တောင်းဆိုမှု `CallLi`（`icode` အင်ကုဒ်）နှင့် ဆာဗာဘက်မှ စီးဆင်းပေးသည့် တုံ့ပြန်ချက်ဖရိမ် `Frame` တို့၏ လိုင်းပုံစံကို သတ်မှတ်ထားပြီး၊ အပေါင်းကိန်းသက်သက် ပြောင်းလဲရှည်လျားနိုင်သော ကိန်း LEB128 အင်ကုဒ်/ဒီကုဒ်လုပ်ခြင်း၊ အခြေအနေ အမျိုးအစား မက်ပ်ပြုခြင်းနှင့် အစုလိုက်တင်ပို့မှု နယ်နိမိတ် စစ်ဆေးခြင်းတို့ကို အတွင်းသွင်းထားသည်။

ရန်းတိုင်းမ်အချိန် စီမံခန့်ခွဲမှု အကောင်အထည်ဖော်မှုကို [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) တွင် ကြည့်ပါ။

## အသုံးပြုပုံနမူနာ

`moon.pkg` တွင် ယူဆောင်ပါ:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

အစုလိုက်တောင်းဆိုမှု စစ်ဆေးမှုကို ဖန်တီးပြီး တုံ့ပြန်ချက်ဖရိမ်များကို အင်ကုဒ်/ဒီကုဒ်လုပ်ပါ:

```moonbit
// ချဲ့ထွင်ဒေတာပါဝင်သော အစုလိုက်ခေါ်ဆိုမှုကို ဖန်တီးပြီး နယ်နိမိတ်ကို စစ်ဆေးပါ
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

// အင်ကုဒ်လုပ်ပြီး တုံ့ပြန်ချက်ဖရိမ်များကို စီးဆင်းစွာ လှည့်ကွင်းကြည့်ပါ
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## အင်တာဖေ့စ် ရှင်းလင်းချက်

### အစုလိုက်တောင်းဆိုမှုများနှင့် ချဲ့ထွင်မှုများ

- `CallLi(id_li, func_li, arg_li, extra_li?)`: HTTP တောင်းဆိုမှုတစ်ခုတည်းဖြင့် သယ်ဆောင်သည့် အစုလိုက်ခေါ်ဆိုမှု ဖော်ပြချက်ဖြစ်ပြီး `icode_encode()`၊ `icode_decode(bytes, limit?)` နှင့် `check(batch_limit?, max_arg_len?, max_body_len?)` တို့ဖြင့် ပါရာမီတာများ၏ တရားဝင်မှုကို စစ်ဆေးနိုင်သည်။
- `CallExtra(ExtraKind, Bytes)`: တောင်းဆိုမှုအစုတစ်ခုလုံးနှင့် အတွဲလဲထားသော ချဲ့ထွင်ဒေတာဖြစ်ပြီး၊ ဖီးလ်များမှာ `kind` နှင့် `data` တို့ဖြစ်သည်။
- `ExtraKind`: ချဲ့ထွင်မှုအမျိုးအစား အမျိုးအစားဖော်ပြချက်ဖြစ်ပြီး လက်ရှိတွင် `CaptchaAnswer` နှင့် `to_byte()` ပြောင်းလဲနည်းကို ပံ့ပိုးထားသည်။
- `EXTRA_CAPTCHA_ANSWER`: Captcha အဖြေ ချဲ့ထွင်မှုအမျိုးအစား၏ ဘိုင်တ်ကိန်းသေတန်ဖိုး။
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: တစ်အစုလိုက်ခေါ်ဆိုမှု၏ အများဆုံးကန့်သတ်ချက်၊ ပါရာမီတာတစ်ခုစီ၏ အများဆုံးရှည်လျားမှုနှင့် တောင်းဆိုမှုကိုယ်ထည်စုစုပေါင်း၏ အများဆုံးရှည်လျားမှုတို့၏ ယေဘုယျတန်ဖိုးများ။

### တုံ့ပြန်ချက်ဖရိမ်များနှင့် အခြေအနေစက်

- `Frame(call_id, state, payload)`: RPC တုံ့ပြန်ချက်ဖရိမ်တစ်ခုချင်းစီ၏ ဖွဲ့စည်းပုံဖြစ်ပြီး၊ ပုံစံမှာ `varint(call_id) | state(1B) | varint(len) | payload` ဖြစ်သည်။
- `Frame::encode()` / `Frame::encode_into(buf)`: `Bytes` အဖြစ် အင်ကုဒ်လုပ်ခြင်း သို့မဟုတ် `@buf.ByteBuf` ထဲသို့ တိုက်ရိုက်ထပ်တိုးရေးသားခြင်း။
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: သတ်မှတ်ထားသော ရွေ့ရာမှ တစ်ဖရိမ်ကို ဒီကုဒ်လုပ်ခြင်း သို့မဟုတ် ဇီရိုးကော်ပီ ဒေတာအပိုင်းကို ဒီကုဒ်လုပ်ခြင်းဖြင့် နောက်ဖရိမ်၏ ရွေ့ရာကို ပြန်ပေးသည်။
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: တုံ့ပြန်ချက်ဖရိမ်အားလုံးကို ဒီကုဒ်လုပ်ခြင်း သို့မဟုတ် ဖရိမ်တစ်ခုစီအလိုက် ကော်လ်ဘက်ဖြင့် လှည့်ကွင်းကြည့်ခြင်း（ကော်လ်ဘက်က `false` ပြန်ပေးပါက အစောပိုင်းတွင် ရပ်တန့်သည်）。
- `State`: ဖရိမ်အခြေအနေ အမျိုးအစားဖော်ပြချက်ဖြစ်ပြီး `Ok`၊ `StreamItem`၊ `StreamEnd`၊ `Err`၊ `Captcha`၊ `NeedSignin`၊ `NoPermission`၊ `RateLimit`၊ `Timeout`၊ `MissFunc`၊ `ArgsInvalid`၊ `BatchLimit`၊ `Internal` နှင့် `MiddlewareErr` တို့ပါဝင်ကာ `to_byte()`၊ `from_byte(b)` နှင့် `is_terminal()` တို့ကိုလည်း ပံ့ပိုးထားသည်။
- `FrameError`: ဖရိမ် ဒီကုဒ်လုပ်ရာတွင် ဖြစ်ပေါ်နိုင်သော အမှားအမျိုးအစားဖြစ်ပြီး `Truncated`၊ `Overflow`၊ `NonMinimalVarint`၊ `BadState(Byte)` တို့ပါဝင်ကာ `message()` ကိုလည်း ပံ့ပိုးထားသည်။
