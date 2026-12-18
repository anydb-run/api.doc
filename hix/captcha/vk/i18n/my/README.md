# hix/captcha/vk

Redis / Valkey အပေါ် အခြေခံထားသော stateless click verification code seed သိမ်းဆည်းရေး backend။

[captcha](https://github.com/anydb-run/api/tree/main/captcha) ၏ `Store` trait ကို အကောင်အထည်ဖော်ပြီး၊ ထုတ်ပေးပြီးသော challenge များ၏ hexadecimal seed များကို TTL ပါသော key ဖြင့် Valkey သို့မဟုတ် Redis တွင် ရေးသွင်းသည်။ စစ်ဆေးမှုအချိန်တွင် replay ကာကွယ်ရန် atomic delete လုပ်ဆောင်ပြီး၊ instance အများအပြားရှိသော service များနှင့် Cloudflare Workers ၏ stateless deployment များအတွက် သင့်လျော်သည်။

Verification code middleware နှင့် line protocol wrapper ကို [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) တွင်၊ Valkey client ကို [vk](https://github.com/anydb-run/api/tree/main/vk) တွင် ကြည့်ပါ။

## အသုံးပြုပုံနမူနာ

`moon.pkg` တွင် import လုပ်ပါ:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

`@vk_client.Executor` ကို အကောင်အထည်ဖော်ထားသော client instance မည်သည့်တစ်ခုကိုမဆို ထည့်သွင်း၍ storage ကို တည်ဆောက်ပြီး verification code service နှင့် ချိတ်ဆက်ပါ:

```moonbit
// Valkey client သို့မဟုတ် Peer client ဖြင့် storage ကို တည်ဆောက်ပါ (မူလ key prefix သည် "cap:" ဖြစ်သည်)
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Interface ရှင်းလင်းချက်

- `VkCaptchaStore(exec, prefix?)`: `@vk_client.Executor` အပေါ် အခြေခံသော verification code storage ကို တည်ဆောက်ပေးပြီး၊ မူလ key prefix သည် `"cap:"` ဖြစ်သည်
- `Store::put(seed, ttl_s~)`: `SET <prefix><hex_seed> 1 EX <ttl_s>` ကို လုပ်ဆောင်၍ စစ်ဆေးမည့် seed ကို ရေးသွင်းသည်
- `Store::del(seed)`: `DEL <prefix><hex_seed>` ကို လုပ်ဆောင်၍ seed ကို consume လုပ်ပြီး ရှိ/မရှိကို ပြန်လည်ပေးသည်။ အောက်ခံ data transmission သို့မဟုတ် protocol error များကို `StoreError` အဖြစ် တစ်သမတ်တည်း ပြောင်းလဲသည်
