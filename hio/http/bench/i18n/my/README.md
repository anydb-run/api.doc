# http/bench

HTTP ပရိုတိုကော အခြေခံအစိတ်အပိုင်းများ၊ middleware pipeline များနှင့် HTTP/1.1 pipeline ဝန်ဆောင်မှု micro-benchmark suite၊ request header ဖတ်ရှုခြင်း၊ route ခွဲဝေခြင်းနှင့် memory pipeline connection ကို ကိုင်တွယ်သည့် အချိန်ကို တိုင်းတာသည်။

[http/base](https://github.com/anydb-run/api/tree/main/http/base)、[http/srv](https://github.com/anydb-run/api/tree/main/http/srv)、[http/mw](https://github.com/anydb-run/api/tree/main/http/mw) နှင့် [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) တို့ အပါအဝင်၊ လက်တွေ့ loopback TCP နှိုင်းယှဉ်မှုကို [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp) တွင် ကြည့်ရှုနိုင်သည်။

## လည်ပတ်နည်း

Native သို့မဟုတ် Wasm-GC အောက်တွင် memory-level HTTP micro-benchmarks ကို လည်ပတ်ပါ：

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Native၊ Wasm-GC micro-benchmarks နှင့် loopback TCP နှိုင်းယှဉ်စမ်းသပ်မှုတို့ကို တစ်ချက်တည်းဖြင့် လည်ပတ်ပါ：

```bash
bun ./http/bench/script/run.js
```

## အကဲဖြတ်မည့်ပရောဂျက်များ

- `headers_get_set_64`：`Headers` ၏ case-insensitive ရှာဖွေခြင်း၊ သတ်မှတ်ခြင်းနှင့် ဖျက်ရှင်းခြင်း လုပ်ဆောင်ချက်များ
- `cookie_get_multi_64`：`@base.cookie_get` ဖြင့် multi-key-value `Cookie` request header မှ သတ်မှတ်ထားသော field ကို ဆွဲယူခြင်း
- `router_mw_put_16`：`Router` ကို `Cors`၊ `RealIp` နှင့် `TraceLog` middleware stack များ ဖြတ်သန်းပြီး `PUT` route ခွဲဝေခြင်း
- `h1_pipe_get_20` / `h1_pipe_put_10`：`@h1.serve_conn` ဖြင့် memory pipeline ပေါ်တွင် HTTP/1.1 pipeline `GET` နှင့် `PUT` request များကို ကိုင်တွယ်ခြင်း
