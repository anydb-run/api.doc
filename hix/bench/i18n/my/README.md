# hix/bench

`hix` RPC ဖရိမ်းဝါး၏ micro-benchmark နှင့် end-to-end scheduling performance test suite ဖြစ်ပြီး wire protocol encode/decode၊ Cookie encoding နှင့် server-side concurrent request dispatching တို့ကို အကျုံးဝင်ကာ Rust native `hix` reference implementation နှင့် နှိုင်းယှဉ်ပါသည်။

အဓိကအစိတ်အပိုင်းများကို [hix/core](https://github.com/anydb-run/api/tree/main/hix/core)၊ [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) နှင့် [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) တို့တွင် ကြည့်ရှုနိုင်ပါသည်။

## လည်ပတ်နည်း

Native သို့မဟုတ် Wasm-GC အောက်တွင် release benchmark ကို လည်ပတ်ပါ။

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Native၊ Wasm-GC နှင့် Rust control group benchmark အားလုံးကို လည်ပတ်ပြီး summary ထုတ်ပါ။

```bash
bun ./hix/bench/script/run.js
```

## အကဲဖြတ်မည့်ပရောဂျက်များ

- `frame_encode_16` / `frame_encode_into_16`：batch response frame များ၏ independent encoding နှင့် buffer reuse encoding
- `frame_decode_16` / `frame_decode_view_16`：batch response frame များ၏ full decoding နှင့် zero-copy view traversal
- `call_li_roundtrip_8`：`CallLi` batch request များ၏ `icode` encode/decode နှင့် parameter validation roundtrip
- `b64url_roundtrip_64`：စက်ပစ္စည်း Cookie ၏ base64url ကုဒ်ပြောင်းခြင်းနှင့် ဖြေရှင်းခြင်း throughput
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`：single unary call၊ concurrent batch call နှင့် server-side streaming push ၏ end-to-end scheduling
- `cookie_i_existing`：`CookieI` middleware ကို mount လုပ်ပြီး valid device Cookie ပါသော complete RPC chain ၏ latency
