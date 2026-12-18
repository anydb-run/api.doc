# hix/cookie/psl

အများသုံး ဆန်းဆက်စာရင်းအပေါ် အခြေခံထားသော မှတ်ပုံတင်နိုင်သည့် ဒိုမိန်းဖြေရှင်းခြင်းနှင့် Cookie ဒိုမိန်းမူဝါဒ ချဲ့ထွင်ခြင်း။

တည်ဆောက်ထားသော စည်းမျဉ်းစာအုပ်အပေါ် အခြေခံ၍ အဆင့်များစွာပါသော အများသုံး ဆန်းဆက်များကို ဖယ်ရှားပြီး ပို့တ်နှင့် မတရားသော အက္ခရာများကို စစ်ဆေးကာ [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) အတွက် အပိုဒိုမိန်းများကို ဖြတ်၍ Cookie များကို အလိုအလျောက် မျှဝေနိုင်သည့် `CookieDomain` မူဝါဒကို ပံ့ပိုးပေးသည်။

## အသုံးပြုပုံနမူနာ

`moon.pkg` တွင် ဖော်ပါသည်များကို ထည့်သွင်းပါ။

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

တောင်းဆိုမှု၏ မှတ်ပုံတင်နိုင်သော ဒိုမိန်းကို အလိုအလျောက် ဆွဲထုတ်ပြီး စက်၏ Cookie များကို မျှဝေပါ။

```moonbit
// api.example.com.cn ၏ Cookie Domain ကို example.com.cn အဖြစ် အလိုအလျောက် သတ်မှတ်ပါ။
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// မှတ်ပုံတင်နိုင်သော ဒိုမိန်းကို သီးခြားဖြေရှင်းပြီး စစ်ဆေးပါ။
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## အင်တာဖေ့စ် ရှင်းလင်းချက်

- `auto_tld()`：တောင်းဆိုမှုဒိုမိန်းအလိုက် မှတ်ပုံတင်နိုင်သော ဒိုမိန်း eTLD+1 ကို ဒိုင်းနမစ်တွက်ချက်ထားသည့် `@cookie.CookieDomain` မူဝါဒကို ပြန်ပေးသည်။ တစ်ခုတည်းသော တက်ဂ်ပါသော ဒိုမိန်း၊ IP သို့မဟုတ် အများသုံး ဆန်းဆက်သက်သက်ဖြစ်ပါက Host-Only အဖြစ် ပြန်လည်သွားသည်။
- `fixed(domain)`：ထည့်သွင်းထားသော တန်ဖိုးသည် တရားဝင်ပြီး အများသုံး ဆန်းဆက်မဟုတ်သော မှတ်ပုံတင်နိုင်သည့် ဒိုမိန်းဖြစ်မဖြစ် စစ်ဆေးသည်။ အတည်ပြုပြီးနောက် သတ်မှတ်ထားသော `@cookie.CookieDomain` ကို ဖန်တီးသည်။ မဟုတ်ပါက `@cookie.CookieError::BadDomain` ကို ပစ်လွှတ်သည်။
- `registrable_domain(host)`：စံပြုထားသော ဟိုးစ်နာမည် (ပို့တ်နှင့် နောက်ဆုံးအမှတ်ကို ဖယ်ရှားပြီး အက္ခရာငယ်အဖြစ် ပြောင်းထားသော) နှင့် သက်ဆိုင်သည့် eTLD+1 ကို ဖြေရှင်းပေးသည်။ ထည့်သွင်းထားသော တန်ဖိုးသည် IP၊ localhost၊ အများသုံး ဆန်းဆက်သက်သက် သို့မဟုတ် ဝါကျပုံစံမမှန်ပါက `None` ကို ပြန်ပေးသည်။
