# hix/captcha

`hix` RPC ဆာဗာအတွက် နှိပ်ချယ် CAPTCHA မီဒီယေးဝဲနှင့် လိုင်းပရိုတိုကော အိတ်ဖက်ခြင်း။

HTTP ရူတ်မီဒီယေးဝဲ တပ်ဆင်ပြီးနောက် `POST /captcha` မေးခွန်းပို့ခြင်းကို အလိုအလျောက် ကိုင်တွယ်ပေးပြီး၊ RPC ကိုင်တွယ်ဖန်ရှင်က `extract_captcha` ကို ခေါ်သုံးသည့်အခါ အစုလိုက်တောင်းဆိုမှု၏ အပိုဆောင်းဒေတာမှ အသုံးပြုသူ၏ နှိပ်ချက်ကိုဩဒိနိတ်များကို ဖြေရှင်းယူကာ အောက်ခံစစ်ဆေးမှုကို ခေါ်သုံးသည်။ စစ်ဆေးမှုမအောင်မြင်ခြင်း သို့မဟုတ် ဒေတာမရှိခြင်းတို့တွင် မေးခွန်းအသစ်နှင့် `Captcha` အခြေအနေဖရိမ်များကို အလိုအလျောက် ပို့ပေးသည်။

အောက်ခံပါတီကယ် CAPTCHA အင်ဂျင်ကို [captcha](https://github.com/anydb-run/api/tree/main/captcha) တွင် ကြည့်ပါ၊ Valkey/Redis အပေါ်အခြေခံသော အခြေအနေမသိမ်းစီးဒ်သိုလှောင်မှုကို [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk) တွင် ကြည့်ပါ။

## အသုံးပြုပုံနမူနာ

`moon.pkg` တွင် ဝင်ရောက်ခေါ်ဆိုပါ：

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

CAPTCHA မီဒီယေးဝဲကို တပ်ဆင်ပြီး ကာကွယ်ထားသော RPC အဆက်အသွယ်တွင် စစ်ဆေးမှုကို ဖြေရှင်းယူပါ：

```moonbit
// အောက်ခံ CAPTCHA နမူနာကို စတင်ဖန်တီးပြီး မီဒီယေးဝဲကို တပ်ဆင်ပါ (မူလသတ်မှတ်ချက်အရ POST /captcha ကို နားထောင်သည်)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// လူနှင့်စက်ခွဲခြားစစ်ဆေးမှု လိုအပ်သော RPC အင်တာဖေ့စ်အတွင်း ဖြေရှင်းယူသူကို ခေါ်ဆိုပါ
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## အင်တာဖေ့စ်ရှင်းလင်းချက်

### မီဒီယေးဝဲနှင့် ဖြေရှင်းယူသူ

- `DEFAULT_CAPTCHA_PATH`：မူလသတ်မှတ်ချက် စိန်ခေါ်မှုဖန်တီးရေး ရူတ်လမ်းကြောင်း `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`：နှိပ်ချက်အဖြေအပိုဆောင်းဒေတာ၏ အမြင့်ဆုံးခွင့်ပြုနိုင်သော ဘိုက်အရေအတွက်
- `CaptchaLayer(cap, path?)`：`@srv.Layer` ကို အကောင်အထည်ဖော်ပြီး `POST <path>` ကို ကြားဖြတ်ကာ `icode` ဖြင့် ကုဒ်သွင်းထားသော စိန်ခေါ်မှုကို ပြန်ပေးပြီး `Cache-Control: no-store` ကို သတ်မှတ်ပေးသည်၊ ထို့ပြင် အောက်ပါ RPC အတွက် စစ်ဆေးမှုနောက်ခံကို ထည့်သွင်းပေးသည်
- `Captcha()`：CAPTCHA အောင်မြင်ကြောင်း သတ်မှတ်ချက်အမျိုးအစား
- `extract_captcha(ctx)`：`ctx.captcha_answer()` မှ နှိပ်ချက်အဖြေကို ဖြေရှင်းယူပြီး စစ်ဆေးသည် (တစ်အစုတွင် တစ်ကြိမ်သာ စစ်ဆေးသည်)။ ဒေတာမရှိခြင်း သို့မဟုတ် စစ်ဆေးမှုမအောင်မြင်ပါက စိန်ခေါ်မှုအသစ်ဖန်တီးပြီး ကုဒ်သွင်းထားသော ဒေတာပါသည့် `Status(Captcha, ...)` ကို ပစ်လွှတ်သည်

### လိုင်းပရိုတိုကောနှင့် ကုဒ်သွင်းခြင်းအကူအညီများ

- `Seed16(bytes)` / `Seed16::try_new(bytes)`：အလျားသတ်မှတ်ထားသော ဘိုက် ၁၆ ပါသည့် CAPTCHA စီးဒ် အိတ်ဖက်အမျိုးအစား
- `WireKind` / `WireRound` / `WireChallenge`：ဖရန့်အင်း `Captcha.hix` နှင့် ကိုက်ညီသော စိန်ခေါ်မှု လိုင်းပရိုတိုကောဖွဲ့စည်းပုံများဖြစ်ပြီး `icode_encode()` နှင့် `icode_decode(bytes, limit?)` ကို ပံ့ပိုးသည်
- `ClickAnswer`：ဖရန့်အင်းမှ တင်သွင်းသော အဖြေဖွဲ့စည်းပုံဖြစ်ပြီး `seed` နှင့် `clicks` ကိုဩဒိနိတ်အများစုတို့ ပါဝင်သည်
- `encode_challenge(ch)`：`@captcha.Challenge` ကို `WireChallenge` အဖြစ် ပြောင်းလဲပြီး ဘိုက်အဖြစ် ကုဒ်သွင်းသည်
- `decode_click_answer(bytes)`：ကလိုင်းန့်ဘက်မှ အဖြေကို ဖြေရှင်းယူပြီး `(seed, Array[@captcha.Click])` အဖြစ် ပြန်ပေးသည်
