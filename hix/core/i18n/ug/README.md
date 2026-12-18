# hix/core

`hix` مۇلازىمەتچى تەرەپ RPC يادرولۇق يۈرۈش مۇھىتى، توپلاملىق سوراشلارنى كود ئېچىش، قوشۇمچە چاقىرىشلارنى پەرۋاسىز ۋاقىتتا تەڭشەش ۋە تاماملىنىش تەرتىپى بويىچە جاۋاب رامكىلىرىنى ئېقىم شەكلىدە قايتۇرۇشقا مەسئۇل.

جاۋاب باشلىقى يېزىش توسۇقى ئارقىلىق `Set-Cookie` بىلەن جاۋاب باشلىقىنى يېزىشنى ماسلاشتۇرىدۇ، توپلام مەزمۇنى كېشىسى ئارقىلىق ئوخشاش توپلام ئىچىدىكى كىملىك، تەستىق كودى قاتارلىق ئاسىنخرون چىقىرىش نەتىجىلىرىنى قايتا ئىشلىتىدۇ، ھەمدە خېرىدار ئۈزۈلگەن ياكى ۋاقىت چەكلىمىسىگە يەتكەندە پۈتمىگەن ۋەزىپىلەرنى ئاپتوماتىك ھالدا ھەرىكەتسىزلەشتۈرىدۇ.

توردا ئالاقە بېكىتمىسىنىڭ تەرىپى [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) دا، HTTP مۇلازىمەت ئاساسى بولسا [http/srv](https://github.com/anydb-run/api/tree/main/http/srv) دا كۆرۈلىدۇ.

## ئىشلىتىش مىسالى

`moon.pkg` ئىچىدە كىرگۈزۈڭ:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

`RpcHandler` نى ئەمەلگە ئاشۇرۇپ HTTP مۇلازىمىتى سۈپىتىدە ئورۇنلاشتۇرۇڭ:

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
      // ئوخشاش توپلام ئىچىدە كۆپ قېتىم چاقىرىش ئوخشاش چىقىرىش نەتىجىسىنى ئورتاق ئىشلىتىدۇ
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // writes_head نى جاكارلىغاندىن كېيىن جاۋاب باشلىقى ۋە Cookie نى بىخەتەر يېزىشقا بولىدۇ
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

// يوللاندۇرغۇچقا ئورۇنلاشتۇرۇپ، توپلاملاشتۇرۇش پارامېتىرلىرىنى تەڭشەڭ
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## ئارايۈز چۈشەندۈرۈشى

### مۇلازىمەت تەڭشەش ۋە كونفىگۇراتسىيەسى

- `RpcHandler`：مۇلازىمەتچى تەرەپ نۇقتىسىنى تارقىتىش ئالاھىدىلىكى، `func_meta(func_id)` ۋە ئاسىنخرون `call(ctx, func_id, call_id, arg, tx)` نى ئۆز ئىچىگە ئالىدۇ
- `FuncMeta`：فۇنكسىيەنىڭ تۇراقلىق تەڭشەش ماتېرىيالى، `is_stream`، `writes_head` ۋە `name` مەيدانلىرىنى ئۆز ئىچىگە ئالىدۇ، `FuncMeta::default()` ئارقىلىق كۆڭۈلدىكى قىممەتنى قۇرغىلى بولىدۇ
- `RpcConfig`：توپلام چەكلىمىسى ۋە ۋاقىت چەكلىمىسى كونفىگۇراتسىيەسى، `batch_limit`، `max_arg_len`، `max_body_len`، `call_timeout_ms`، `stream_timeout_ms` ۋە `head_barrier_timeout_ms` نى ئۆز ئىچىگە ئالىدۇ
- `RpcConfig::max_raw_len()`：ماتېرىيال يۈكىنىمۇ ئۆز ئىچىگە ئالغان سوراش بەدىنىنىڭ بايت چەك قىممىتىنى ھېسابلايدۇ
- `RpcService(handler, cfg?)`：`RpcHandler` نى `@srv.Service` قىلىپ ئوراپ، `PUT` توپلاملىق سوراشلىرىنى قوبۇل قىلىپ، رامكىلارنى ئېقىم شەكلىدە قايتۇرىدۇ
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`：جاۋاب باشلىقى يېزىش توسۇقىنىڭ كۆڭۈلدىكى ساقلاش ۋاقىت چەكلىمىسىنى مىللىسېكۇنت بىلەن ئىپادىلەيدۇ

### توپلام مەزمۇنى ۋە چىقىرىش قورالى

- `Ctx(req, extra_li?, resp_headers?)`：بىر قېتىملىق HTTP توپلاملىق سوراشىدا ئورتاق ئىشلىتىلىدىغان ئىجرا مەزمۇنى
- `Ctx::extract(key, loader)`：تىپلىق ئاچقۇچ `ExtKey[T]` بويىچە ئوخشاش توپلام ئىچىدە `loader` نى پەقەت بىر قېتىملا ئىجرا قىلىپ، نەتىجە ياكى خاتالىقنى كېشىدە ساقلايدۇ
- `ExtKey()`：دۇنياۋى بويىچە بىردىنبىر توپلاملىق چىقىرىش قورالى تىپ ئاچقۇچىنى تەقسىملەيدۇ
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`：ئاستىدىكى سوراش باشلىقى، دومېن، تەھلىل قىلىنغان خېرىدار IP سى، سوراش خاسلىقى ۋە مۇھىت ئۆزگەرگۈچىلىرىنى ئوقۇيدۇ
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`：تىپ بايتى بويىچە توپلام قوشۇمچە يۈكى ياكى تەستىق كودى جاۋابىنى ئوقۇيدۇ
- `Ctx::resp_headers()`：يېزىش توسۇقى قويۇۋېتىلگەندىن كېيىن چىقىرىلىدىغان جاۋاب باشلىقى توپلىمىنى ئالىدۇ
- `ClientIp` / `extract_client_ip(ctx)`：`@mw.RealIp` ياكى قارشى تەرەپ ئادرېسى تەھلىلى ئارقىلىق چىقىرىلغان خېرىدار IP سىنى ئالىدۇ، `to_string()` ئارقىلىق سۆز قىلىپ ئايلاندۇرىدۇ
- `SetHeader(ctx)`：جاۋاب باشلىقىغا يېزىش ئۈچۈن `set(name, value)` ۋە `append(name, value)` نى تەمىنلەيدۇ
- `SetCookie(ctx)`：`Set-Cookie` يېزىش ئۈچۈن `set(attr)`، `set_max(name, value, domain?)` ۋە `del(name, domain?)` نى تەمىنلەيدۇ

### جاۋاب رامكىسى ۋە ئېقىم شەكلىدە يوللاش

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`：مۇۋەپپەقىيەتلىك ھالەت رامكىسى ۋە `icode` كودلىنىدىغان قايتۇرۇش قىممىتىنى يوللايدۇ
- `FrameTx::send_err(err)`：سودا خاتالىقى رامكىسى ۋە `icode` كودلىنىدىغان خاتالىق قىممىتىنى يوللايدۇ
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`：بەلگىلەنگەن بېكىتمە ھالەت رامكىسىنى يوللاپ، يېزىش توسۇقىنى ئاپتوماتىك قويۇۋېتىدۇ
- `FrameTx::release_head()` / `FrameTx::is_closed()`：يېزىش توسۇقىنى قولدا قويۇۋېتىدۇ ياكى خېرىدارنىڭ ئۈزۈلگەن-ئۈزۈلمىگەنلىكىنى تەكشۈرىدۇ
- `StreamTx(tx)`：`FrameTx` نى ئوراپ، مۇلازىمەتچى تەرەپنىڭ ئېقىم شەكلىدە يوللاش قورالى بولۇپ، `send(item)`، `send_raw(payload)` ۋە `is_closed()` نى تەمىنلەيدۇ
- `StatusError`：چىقىرىش قورالى ياكى ياردەمچى لوگىكىدىن چىققان ھالەت خاتالىقى، `Status(@wire.State, Bytes)`، `from_state(state)`، `with_payload(state, val)` ۋە `message()` نى ئۆز ئىچىگە ئالىدۇ
