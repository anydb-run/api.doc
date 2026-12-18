# hix/core

`hix` ဆာဗာ RPC အဓိက runtime သည် အစုလိုက်တောင်းဆိုမှုများကို ဖြေရှင်းခြင်း၊ အောက်ခေါင်းခေါ်ဆိုမှုများကို တစ်ပြိုင်နက်စီမံခန့်ခွဲခြင်းနှင့် ပြီးစီးမှုအစဉ်အလိုက် response frame များကို စီးဆင်းပုံစံဖြင့် ပြန်ရေးသားခြင်းတို့ကို တာဝန်ယူသည်။

response header write barrier မှတစ်ဆင့် `Set-Cookie` နှင့် response header ရေးသားမှုများကို ညှိနှိုင်းပေးပြီး၊ အစုတစ်ခုအတွင်းရှိ အထောက်အထား၊ verification code စသည့် အဆင့်မြင့်ဆွဲယူမှုရလဒ်များကို အစုလိုက် context cache မှတစ်ဆင့် ပြန်လည်အသုံးပြုသည်။ client က ချိတ်ဆက်မှုဖြတ်တောက်သည့်အခါ သို့မဟုတ် timeout ဖြစ်သည့်အခါ မပြီးစီးသေးသော task များကိုလည်း အလိုအလျောက် ရုပ်သိမ်းပေးသည်။

အွန်လိုင်းဆက်သွယ်ရေး protocol သတ်မှတ်ချက်များကို [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) တွင် တွေ့မြင်နိုင်ပြီး၊ HTTP ဆာဗာအခြေခံကို [http/srv](https://github.com/anydb-run/api/tree/main/http/srv) တွင် တွေ့မြင်နိုင်သည်။

## အသုံးပြုနမူနာ

`moon.pkg` တွင် import လုပ်ပါ-

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

`RpcHandler` ကို အကောင်အထည်ဖော်ပြီး HTTP ဆာဗာအဖြစ် mount လုပ်ပါ-

```moonbit
priv struct MyApi {
  ext_user : @core.ExtKey[String]
}

impl @core.RpcHandler for MyApi with fn func_meta(_self, func_id) {
  match func_id {
    1U => { is_stream: false, writes_head: false, name: "echo", }
    2U => { is_stream: false, writes_head: true, name: "signin", }
    3U => { is_stream: true, writes_head: false, name: "ticks", }
    _ => @core.FuncMeta::default()
  }
}

impl @core.RpcHandler for MyApi with fn call(self, ctx, func_id, _call_id, arg, tx) {
  match func_id {
    1U => {
      // အစုတစ်ခုအတွင်း အကြိမ်ကြိမ်ခေါ်ဆိုမှုများသည် ဆွဲယူသူရလဒ်တစ်ခုတည်းကို မျှဝေသည်
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // writes_head ကို ကြိုတင်ကြေညာပြီးနောက် response header နှင့် Cookie များကို ဘေးကင်းစွာ ရေးသားနိုင်သည်
      @core.SetCookie(ctx).set_max("sid", "tok")
      @core.SetHeader(ctx).set("X-Role", "member")
      tx.send_ok("ok")
    }
    3U => {
      let stx : @core.StreamTx[UInt32] = @core.StreamTx(tx)
      for i in 0U..<5U {
        if !stx.send(i) {
          break
        }
      }
      tx.send_status(StreamEnd)
    }
    _ => tx.send_status(MissFunc)
  }
}

// router တွင် mount လုပ်ပြီး batch processing parameter များကို configure လုပ်ပါ
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Interface ရှင်းလင်းချက်

### ဆာဗာ scheduling နှင့် configuration

- `RpcHandler`- ဆာဗာ endpoint ဖြန့်ဝေမှု characteristics ဖြစ်ပြီး `func_meta(func_id)` နှင့် အဆင့်မြင့် `call(ctx, func_id, call_id, arg, tx)` တို့ ပါဝင်သည်
- `FuncMeta`- function static scheduling metadata ဖြစ်ပြီး `is_stream`၊ `writes_head` နှင့် `name` fields များ ပါဝင်သည်။ `FuncMeta::default()` ဖြင့် default value များကို ဖန်တီးနိုင်သည်
- `RpcConfig`- batch limit နှင့် timeout configuration ဖြစ်ပြီး `batch_limit`၊ `max_arg_len`၊ `max_body_len`၊ `call_timeout_ms`၊ `stream_timeout_ms` နှင့် `head_barrier_timeout_ms` တို့ ပါဝင်သည်
- `RpcConfig::max_raw_len()`- metadata overhead ပါဝင်သော request body byte အမြင့်ဆုံးပမာဏကို တွက်ချက်ပေးသည်
- `RpcService(handler, cfg?)`- `RpcHandler` ကို `@srv.Service` အဖြစ် wrap လုပ်ပြီး `PUT` အစုလိုက်တောင်းဆိုမှုများကို လက်ခံကာ response frame များကို စီးဆင်းပုံစံဖြင့် ပြန်ပေးသည်
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`- response header ရေးသားမှု barrier ၏ default စောင့်ဆိုင်း timeout millisecond ပမာဏ

### Batch context နှင့် extractor

- `Ctx(req, extra_li?, resp_headers?)`- HTTP အစုလိုက်တောင်းဆိုမှုတစ်ခုစီအတွက် မျှဝေသော execution context ဖြစ်သည်
- `Ctx::extract(key, loader)`- type-aware key `ExtKey[T]` အရ အစုတစ်ခုအတွင်း `loader` ကို တစ်ကြိမ်တည်းသာ run ပြီး ရလဒ် သို့မဟုတ် error ကို cache လုပ်သည်
- `ExtKey()`- global တွင် unique ဖြစ်သော batch extractor type key ကို allocate လုပ်သည်
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`- အောက်ခံ request header၊ domain၊ ဖြေရှင်းထားသော client IP၊ request attribute နှင့် environment variable များကို ဖတ်ရှုနိုင်သည်
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`- type byte အရ batch extension payload သို့မဟုတ် verification code အဖြေကို ဖတ်ရှုနိုင်သည်
- `Ctx::resp_headers()`- write barrier ပြန်လည်လွှတ်ပေးပြီးနောက် ထုတ်ပြန်မည့် response header set ကို ရယူနိုင်သည်
- `ClientIp` / `extract_client_ip(ctx)`- `@mw.RealIp` သို့မဟုတ် peer address resolution မှတစ်ဆင့် ရရှိသော client IP ကို ဆွဲယူပေးပြီး `to_string()` ဖြင့် string အဖြစ် ပြောင်းနိုင်သည်
- `SetHeader(ctx)`- response header ရေးသားရန် `set(name, value)` နှင့် `append(name, value)` တို့ကို ပံ့ပိုးပေးသည်
- `SetCookie(ctx)`- `Set-Cookie` ရေးသားရန် `set(attr)`၊ `set_max(name, value, domain?)` နှင့် `del(name, domain?)` တို့ကို ပံ့ပိုးပေးသည်

### Response frame နှင့် streaming ပို့မှု

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`- success status frame နှင့် `icode` ဖြင့် encode လုပ်ထားသော return value ကို ပို့သည်
- `FrameTx::send_err(err)`- business error frame နှင့် `icode` ဖြင့် encode လုပ်ထားသော error value ကို ပို့သည်
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`- သတ်မှတ်ထားသော protocol status frame ကို ပို့ပြီး write barrier ကို အလိုအလျောက် ပြန်လည်လွှတ်ပေးသည်
- `FrameTx::release_head()` / `FrameTx::is_closed()`- write barrier ကို လက်ဖြင့် ပြန်လည်လွှတ်ခြင်း သို့မဟုတ် client က ချိတ်ဆက်မှုဖြတ်တောက်ပြီးသား ဖြစ်မဖြစ် စစ်ဆေးခြင်း
- `StreamTx(tx)`- `FrameTx` ကို wrap လုပ်ထားသော server-side streaming sender ဖြစ်ပြီး `send(item)`၊ `send_raw(payload)` နှင့် `is_closed()` တို့ကို ပံ့ပိုးသည်
- `StatusError`- extractor သို့မဟုတ် အကူအညီပေး logic များက ပစ်လွှတ်သော status exception ဖြစ်ပြီး `Status(@wire.State, Bytes)`၊ `from_state(state)`၊ `with_payload(state, val)` နှင့် `message()` တို့ ပါဝင်သည်
