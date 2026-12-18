# hix/core

`hix` የሰርቨር RPC ዋና የሥራ ጊዜ ሥርዓት፣ የቡድን ጥያቄዎችን ለመቀነስ፣ ንዑስ ጥሪዎችን በአብሮ ለማስተዳደር እና ምላሽ ፍሬሞችን በተጠናቀቁበት ቅደም ተከተል በፍሰት ለመመለስ ይሰራል።

በምላሽ ራስ የጽሑፍ መከላከያ ሳጥን በመጠቀም `Set-Cookie` እና የምላሽ ራስ ጽሑፍን ያስተካክላል፤ በቡድን ዐውድ ማከማቻ ውስጥ በተመሳሳይ ቡድን ውስጥ የሚጠቀሙትን ማንነት፣ የማረጋገጫ ኮድ እና ሌሎች የአሲንክሮኒስ ማውጣት ውጤቶች እንደገና ይጠቀማል፤ ደንበኛው ግንኙነት ሲቋረጥ ወይም ጊዜው ሲያልፍም ያልተጠናቀቁትን ተግባራት በራሱ ይሰረዛል።

በመስመር ላይ የግንኙነት ፕሮቶኮል መግለጫውን [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) ውስጥ፣ የHTTP ሰርቨር መሠረቱን ደግሞ [http/srv](https://github.com/anydb-run/api/tree/main/http/srv) ውስጥ ይመልከቱ።

## የአጠቃቀም ምሳሌ

በ`moon.pkg` ውስጥ ያስገቡ፦

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

`RpcHandler`ን አፈጻጸም አድርገው እንደ HTTP ሰርቨር ያስገጥሙ፦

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
      // በተመሳሳይ ቡድን ውስጥ በተደጋጋሚ የሚደረጉ ጥሪዎች የአንድን የማውጣት ውጤት ይካፈላሉ
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // `writes_head`ን ከገለጹ በኋላ የምላሽ ራስን እና Cookieን በደህና መጻፍ ይቻላል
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

// ወደ ሮተር አስገጥመው የቡድን ማቀናበሪያ መለኪያዎችን ያዘጋጁ
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## የመሳሪያዎች መግለጫ

### የሰርቨር ማስተዳደር እና አወቃቀር

- `RpcHandler`፦ የሰርቨር ነጥብ ስርጭት ባህሪ፤ `func_meta(func_id)` እና አሲንክሮኒስ `call(ctx, func_id, call_id, arg, tx)`ን ያካትታል።
- `FuncMeta`፦ የፈንክሽን ቋሚ ማስተዳደር መታወቂያ፤ `is_stream`፣ `writes_head` እና `name` ሜዳዎችን ይዟል፤ መነሻ እሴትን ለመገንባት `FuncMeta::default()`ን መጠቀም ይቻላል።
- `RpcConfig`፦ የቡድን ገደቦች እና የጊዜ ማለፍ አወቃቀር፤ `batch_limit`፣ `max_arg_len`፣ `max_body_len`፣ `call_timeout_ms`፣ `stream_timeout_ms` እና `head_barrier_timeout_ms`ን ያካትታል።
- `RpcConfig::max_raw_len()`፦ የመታወቂያ መረጃን የመጨመር ወጪ ጨምሮ የጥያቄ አካልን የባይቶች ከፍተኛ ወሰን ያሰላል።
- `RpcService(handler, cfg?)`፦ `RpcHandler`ን እንደ `@srv.Service` ይጠቅላል፤ `PUT` የቡድን ጥያቄዎችን ይቀበላል እና ፍሬሞችን በፍሰት ይመልሳል።
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`፦ የምላሽ ራስ የጽሑፍ መከላከያን ለመጠበቅ የሚጠቀመው መነሻ የሚሊሰከንድ ጊዜ ማለፍ።

### የቡድን ዐውድ እና የማውጣት መሳሪያ

- `Ctx(req, extra_li?, resp_headers?)`፦ ለአንድ የHTTP የቡድን ጥያቄ የሚካፈል የአፈጻጸም ዐውድ።
- `Ctx::extract(key, loader)`፦ በተደራጁ ቁልፍ `ExtKey[T]` መሠረት በተመሳሳይ ቡድን ውስጥ `loader`ን አንድ ጊዜ ብቻ ያስፈጽማል፤ ውጤቱን ወይም ስህተቱንም ያከማቻል።
- `ExtKey()`፦ በዓለም ዙሪን ለቡድን የማውጣት መሳሪያዎች ልዩ የዓይነት ቁልፍ ይመድባል።
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`፦ የመሠረታዊውን ጥያቄ ራስ፣ የዶሜይን ስም፣ የተተረጎመውን የደንበኛ IP፣ የጥያቄ ባህሪያት እና የአካባቢ ተለዋዋጮች ያንብባሉ።
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`፦ በዓይነት ባይቶች መሠረት የቡድን ተጨማሪ ጭነትን ወይም የካፕቻ መልስን ያንብባሉ።
- `Ctx::resp_headers()`፦ የጽሑፍ መከላከያው ከተለቀቀ በኋላ የሚለቀቁትን የምላሽ ራስ ስብስብ ያገኛል።
- `ClientIp` / `extract_client_ip(ctx)`፦ በ`@mw.RealIp` ወይም በተቃራኒው ጫፍ አድራሻ ትንተና የተገኘውን የደንበኛ IP ያውጣል፤ `to_string()` ወደ ጽሑፍ ይለውጠዋል።
- `SetHeader(ctx)`፦ የምላሽ ራስን ለመጻፍ `set(name, value)` እና `append(name, value)` ያቀርባል።
- `SetCookie(ctx)`፦ `Set-Cookie`ን ለመጻፍ `set(attr)`፣ `set_max(name, value, domain?)` እና `del(name, domain?)` ያቀርባል።

### የምላሽ ፍሬም እና በፍሰት ልኬት

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`፦ የተሳካ ሁኔታ ፍሬም እና በ`icode` የተመዘገበ የመመለሻ እሴት ይልካሉ።
- `FrameTx::send_err(err)`፦ የንግድ ስህተት ፍሬም እና በ`icode` የተመዘገበ የስህተት እሴት ይልካል።
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`፦ የተወሰነ የፕሮቶኮል ሁኔታ ፍሬም ይልካሉ እና የጽሑፍ መከላከያውን በራሱ ይለቃሉ።
- `FrameTx::release_head()` / `FrameTx::is_closed()`፦ የጽሑፍ መከላከያውን በእጅ ይለቃሉ ወይም ደንበኛው ግንኙነቱን ጨርሶ እንደሆነ ይመረምራሉ።
- `StreamTx(tx)`፦ `FrameTx`ን እንደ ሰርቨር የፍሰት ላኪ ይጠቅላል፤ `send(item)`፣ `send_raw(payload)` እና `is_closed()`ን ያቀርባል።
- `StatusError`፦ በማውጣት መሳሪያዎች ወይም በረዳት ሎጂክ የሚለቀቅ የሁኔታ ስህተት፤ `Status(@wire.State, Bytes)`፣ `from_state(state)`፣ `with_payload(state, val)` እና `message()`ን ያካትታል።
