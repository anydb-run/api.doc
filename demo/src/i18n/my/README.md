# demo/app

ပစ်မှတ်အမျိုးမျိုးအတွက် full-stack နမူနာအက်ပ်၏ အဓိက routing ပေါင်းစပ် package ဖြစ်ပြီး Native နှင့် Cloudflare Workers တွင် လည်ပတ်နိုင်သည်။

ကုဒ်ထုတ်လုပ်ကိရိယာမှ ထွက်ပေါ်သော `/todo` နှင့် `/probe` RPC ဝန်ဆောင်မှုများ၊ ကျန်းမာရေးစစ်ဆေးမှု endpoint `/health`၊ နှိပ်ဖြတ် CAPTCHA၊ device Cookie၊ request body rate limiting၊ CORS၊ တကယ့် IP resolve နှင့် trace log middleware များကို ပေါင်းစပ်ထားသည်။

နမူနာ interface သတ်မှတ်ချက်များကို [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) နှင့် [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) တို့တွင် ကြည့်ရှုနိုင်ပြီး၊ ထုတ်လုပ်ထားသော ကုဒ်များကို [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) တွင် ကြည့်ရှုနိုင်သည်။

## အသုံးပြုပုံနမူနာ

`moon.pkg` တွင် ဝင်ရောက်ခေါ်ဆိုပါ-

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Routing service ကို build လုပ်ပြီး host HTTP server တွင် mount လုပ်ပါ-

```moonbit
// ပုံမှန် in-memory CAPTCHA storage ကို အသုံးပြု၍ service instance ကို build လုပ်ပါ
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// သို့မဟုတ် ကိုယ်ပိုင် CAPTCHA storage ကို ရှင်းလင်းစွာ ထည့်သွင်းပါ (ဥပမာ @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Full-end integration test များကို run လုပ်ကာ health check၊ CAPTCHA၊ batch RPC၊ streaming push နှင့် probe interface များကို စစ်ဆေးအတည်ပြုပါ-

```bash
moon test demo/app
```

## Interface ရှင်းလင်းချက်

- `DEFAULT_BODY_LIMIT`：ပုံမှန် request body byte အများဆုံးပမာဏဖြစ်ပြီး 1 MiB အဖြစ် သတ်မှတ်ထားသည်
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`：in-memory CAPTCHA storage ကို အသုံးပြု၍ ပြည့်စုံသော `@srv.Service` ကို build လုပ်သည်။ တရားဝင်အလျားရှိသော salt value မပေးထားပါက အလိုအလျောက် random value တစ်ခုကို ထုတ်လုပ်သည်
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`：`@captcha.Store` ကို implement လုပ်ထားသော storage backend မည်သည့်မဆို အသုံးပြု၍ routing service ကို build လုပ်ပြီး health check၊ ထုတ်လုပ်ထားသော RPC route များနှင့် `CaptchaLayer`၊ `CookieI`၊ `BodyLimit`၊ `Cors`၊ `RealIp`၊ `TraceLog` တို့ကို အစဉ်လိုက် mount လုပ်သည်
- `reset_demo_state()`：နမူနာ in-memory အတွင်းရှိ to-do storage state ကို ပြန်လည်သတ်မှတ်သည် (test isolation အတွက် အသုံးပြုသည်)
