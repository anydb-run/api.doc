# demo/cf

[hix/core](https://github.com/anydb-run/api/tree/main/hix/core) အပေါ်အခြေခံ၍ Cloudflare Workers Wasm-GC တွင် binary RPC နှင့် captcha endpoint များကို လည်ပတ်ပေးသော backend နမူနာဖြစ်ပြီး၊ `cloudflare:sockets` ဖြင့် PostgreSQL နှင့် Valkey node များကို probe လုပ်သည် (static file များကို serve မလုပ်ပါ)။

dynamic request များကို non-JSPI callback bridge မှတစ်ဆင့် MoonBit coroutine သို့ ဝင်ရောက်စေပြီး native entry နှင့် တူညီသော business routing နှင့် multi-node failover ကို အကောင်အထည်ဖော်သည်။

frontend ပူးပေါင်းစမ်းသပ်မှု (ဥပမာ `Captcha.hix`) အတွက် `~/rs/any/webc` တွင် `bun dev` ကို run ပြီး၊ default တွင် port `18762` ကို listen လုပ်သော `bun demo/cf/dev.js` နှင့်အတူ အသုံးပြုပါ။

## ဖွဲ့စည်းပုံနှင့် ပြန်လည်အသုံးပြုမှု

- Target မျိုးစုံအတွက် probe adapter library [demo/db](https://github.com/anydb-run/api/tree/main/demo/db)：`PG_URL` နှင့် `VK_URL` ဖတ်ရှုမှုအပြင် multi-node စစ်ဆေးမှု logic များကို ထုပ်ပိုးထားပြီး ဤနမူနာနှင့် [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) တို့အတွက် အတူတကွ ခေါ်ဆိုရန် ပံ့ပိုးသည်
- Entry point glue [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt)：module initialize ခြင်းအခါ `@cf_sock.init_cf_sockets()`၊ `@demo_db.register()` နှင့် route factory များကို register လုပ်ပြီး host သို့ `cf_on` နှင့် `http_start` ကို export လုပ်သည်
- socket bridge entry [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js)：pure HTTP bridge အပေါ်တွင် `cloudflare:sockets` ကို တပ်ဆင်ပြီး၊ [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) မှ request များကို bridge layer သို့ တိုက်ရိုက် forward လုပ်သည်
- ပုံပေါင်း script များနှင့် test helper များ：[demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) သည် binary frame encode/decode နှင့် function identifier ဖတ်ရှုမှုကို တာဝန်ယူပြီး [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) သည် `workerd` runtime directory ကို assemble လုပ်ကာ [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) သည် local mock service ကို ပံ့ပိုးပေးသည်

## စွမ်းဆောင်ရည်နှင့် အရွယ်အစား ကောင်းမွန်အောင်လုပ်ခြင်း

- Inline SIMD128 instruction များ：[buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) သည် `wasm` နှင့် `wasm-gc` target များတွင် [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) ကို enable လုပ်ပြီး `@simd` vector instruction များဖြင့် buffer byte search ကို အရှိန်မြှင့်ပေးသည်
- တစ်သမတ်တည်း optimization preset：[tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) နှင့် [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) တို့သည် Cloudflare Workers ပံ့ပိုးသော feature set ကို ထိန်းသိမ်းပြီး [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) နှင့် [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) တို့မှ default အဖြစ် enable လုပ်ထားသည်
- Release trim နှင့် debug ဟန်ချက်ညီမှု：Release build တွင် `--closed-world`၊ `--type-finalizing`၊ `--type-merging`၊ `--optimize-casts`၊ `--gufa-optimizing`၊ `-Oz` နှင့် `--strip-*` များဖြင့် debug section များကို ဖယ်ရှားသည်။ Debug build တွင် `-O1 -g` ကို အသုံးပြု၍ debug symbol များကို ထိန်းသိမ်းထားပြီး script မှ `--opt` ဖြင့် optimization level ကို overwrite လုပ်နိုင်သည်
- Link-time string optimization：[demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) သည် `use-js-builtin-string` နှင့် `imported-string-constants` တို့ကို enable လုပ်ပြီး `wasm_esm_integration_builtins` နှင့် ပေါင်းစပ်ကာ string bridge အရွယ်အစားကို လျှော့ချသည်

## ကိန်းရှင်ရှင်းလင်းချက်

- Target Worker နာမည်：local `demo/cf/conf/cf/CF.js` တွင် `CF_NAME` ကို export လုပ်ပါ၊ သို့မဟုတ် environment variable `CF_WORKER_NAME` ဖြင့် overwrite လုပ်နိုင်သည်။ configure မလုပ်ထားပါက [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js) သို့ ပြန်လည် fallback လုပ်သည်
- API credentials：`~/.config/token/cf.js` တွင် `CF_TOKEN` နှင့် `CF_ID` ကို export လုပ်ပါ
- ဒေတာဘေ့စ်နှင့် ကက်ရှ် ရှာဖွေစစ်ဆေးမှု- `demo/cf/conf/cf/env.js` သို့မဟုတ် ပတ်ဝန်းကျင်ပြောင်းလဲတန်ဖိုးများတွင် `PG_URL`၊ `VK_URL` ကို သတ်မှတ်ပါ၊ တန်းတူညီမျှသော နိုဒ်များစွာကို အင်္ဂလိပ်စာရှင်းလင်းမှတ် (,) ဖြင့် ခွဲထားပါ၊ [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) သည် ၎င်းတို့ကို `secret_text` အဖြစ် ခွဲခြားသတ်မှတ်၍ တင်သွင်းချိတ်ဆက်ပေးမည်

```sh
# နိုဒ်များစွာ ချိတ်ဆက်မှုစာတန်း နမူနာ
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## လည်ပတ်ခြင်းနှင့် ဖြန့်ကျက်ခြင်း

```sh
# demo/native နှင့် demo/cf တို့ကို cover လုပ်သော end-to-end test များကို run ပါ (SIMD128၊ RPC၊ captcha နှင့် failover တို့ကို validate လုပ်သည်)
bun test ./demo/test.js

# local workerd dev server ကို start ပါ (default တွင် http://127.0.0.1:18762 ကို listen လုပ်သည်)
bun demo/cf/dev.js

# Debug နှင့် Release အကောင်းဆုံးပြုလုပ်မှုအဆင့်များဖြင့် ထုတ်ကုန်များကို အသီးသီး ကွန်ပိုင်းလုပ်ပါ
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# ပက်ကေ့ချ်ကို အကောင်းဆုံးပြုလုပ်ပြီး Cloudflare Workers သို့ တင်သွင်းဖြန့်ကျက်ကာ အွန်လိုင်းစစ်ဆေးမှုကို လည်ပတ်ပါ
bun demo/cf/dist.js
```
