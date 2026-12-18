# log

ကွန်ရက်ပေါင်းစုံအတွက် ဖွဲ့စည်းပုံပြင် log library တစ်ခု (native, wasm, wasm-gc, js များကို ပံ့ပိုးသည်)၊ အတွင်းပိုင်း package များအပေါ် မှီခိုမှု သုည၊ အချိန်ကြာမြင့်မှုကို millisecond ယူနစ်ဖြင့် တစ်သမတ်စွာ တိုင်းတာကာ ဒသမတစ်နေရာထိ ထိန်းသိမ်းသည် (ဥပမာ `ms=0.3`)၊ module scope အလိုက် filter လုပ်နိုင်ပြီး နှေးကွေးသော request/query များကို အလိုအလျောက် alert အဆင့်မြှင့် ပေးနိုင်သည်၊ HTTP, `hix` RPC, PostgreSQL နှင့် Valkey နှင့် ပြတ်သားစွာ ပေါင်းစပ်နိုင်သည်။

## အဓိက လက္ခဏာများ

- **ကွန်ရက်ပေါင်းစုံအတွက် ဘေးကင်းသော output**：`native`/`js` သည် standard output သို့ အလိုအလျောက် output ပေးပြီး `wasm`/`wasm-gc` တွင်မူ empty implementation ကို အသုံးပြုသည် (`spectest` import များ ထည့်သွင်းမှုကို ရှောင်ရှားရန်)။ Cloudflare Workers တွင် [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) က host `console.debug`/`log`/`warn`/`error` တို့ကို အလိုအလျောက် mount ပေးသည်။
- **တစ်သမတ်တည်း အချိန်ယူမှုပုံစံ (ms၊ ဒသမတစ်နေရာထိ)**：`@exec.now_us()` နှင့် `@log.us_to_ms(...)` တို့ဖြင့် microsecond level monotonic အချိန်ယူမှုကို စုဆောင်းပြီး `@log.ms` နှင့် `format_ms` တို့က ဒသမတစ်နေရာထိ ထိန်းသိမ်းထားသော millisecond တန်ဖိုးများအဖြစ် တစ်သမတ်တည်း render ပေးသည် (ဥပမာ `ms=0.3`၊ `ms=12.0`)။
- **ပုံစံနှစ်မျိုး ပံ့ပိုးမှု**：လူသားဖတ်ရှုနိုင်သော `Text` (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) နှင့် တစ်ကြောင်းတည်း `Json` (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`) နှစ်မျိုးစလုံးကို ပံ့ပိုးသည်။
- **scope level နှင့် နှေးကွေးမှု threshold**：global `Level` (`Debug` / `Info` / `Warn` / `Error` / `Off`)၊ `set_scope_level` ဖြင့် domain အလိုက် ထိန်းချုပ်မှုနှင့် `set_slow_ms` သို့မဟုတ် environment variable များ (`LOG_LEVEL`၊ `LOG_FORMAT`၊ `LOG_MAX_LEN`၊ `LOG_SLOW_MS`၊ `LOG_HTTP_SLOW_MS`၊ `LOG_RPC_SLOW_MS`၊ `LOG_PG_SLOW_MS`၊ `LOG_VK_SLOW_MS`) ဖြင့် ကိန်းသေတန်ဖိုး သတ်မှတ်နိုင်သည်။
- **လမ်းကြောင်းတစ်လျှောက် အလိုအလျောက် trace point ထည့်သွင်းမှု**：
  - **HTTP**：`@mw.TraceLog::with_log()` က `[http]` request method (`GET`/`PUT`/`POST` စသည်တို့)၊ path၊ query string၊ status code၊ `ok`၊ client IP နှင့် အချိန်ကြာမြင့်မှု `ms` တို့ကို အလိုအလျောက် မှတ်တမ်းတင်ပေးသည်။
  - **`hix` RPC**：`@core.RpcConfig::default().with_log()` ကို `hix/gen` နှင့်အတူ အသုံးပြု၍ `[rpc]` function name၊ call ID၊ decode လုပ်ပြီးသော request parameters (`#derive(Debug)`)၊ response status နှင့် status code၊ business error၊ `ok` နှင့် အချိန်ကြာမြင့်မှု `ms` တို့ကို အလိုအလျောက် မှတ်တမ်းတင်ပေးသည်။
  - **PostgreSQL**：`@pg` က `[pg]` node၊ database name၊ SQL၊ parameters list၊ `ok`၊ error နှင့် အချိန်ကြာမြင့်မှု `ms` တို့ကို အလိုအလျောက် မှတ်တမ်းတင်ပေးသည်။
  - **Valkey**：`@vk` က `[vk]` node၊ command သို့မဟုတ် pipeline summary၊ parameters (`AUTH` နှင့် `HELLO ... AUTH` password များကို `"***"` အဖြစ် အလိုအလျောက် mask လုပ်ပေးသည်)၊ `ok`၊ error နှင့် အချိန်ကြာမြင့်မှု `ms` တို့ကို အလိုအလျောက် မှတ်တမ်းတင်ပေးသည်။

## လျင်မြန်စွာ စတင်အသုံးပြုနည်း

```moonbit
// code initialization (default level သည် Off ဖြစ်သဖြင့် test နှင့် benchmark များကို မထိခိုက်စေရန်)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// သို့မဟုတ် environment variable များမှ initialization လုပ်နိုင်သည် (ဥပမာ LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
