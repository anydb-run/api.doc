# hix/core

ڕان‌تایمی ناوەکیی RPCی لای خزمەتگوزارە `hix`؛ کە بەرپرسیارە بۆ دیکۆدکردنی داواکارییە کۆمەڵەییەکان، ڕێکخستنی بانگەکانی ژێرەوە بە شێوەی هاوکاتی و نووسینەوەی فریمەکانی وەڵام بە ڕیزبەندی تەواوبوونیان بە شێوەی ڕەوتی.

لە ڕێگەی بەربەستی نووسینی سەری وەڵامەوە، نووسینی `Set-Cookie` و سەری وەڵام هەماهەنگ دەکات؛ بە کاشەی سیاقی کۆمەڵەیی ئەنجامە ئەسینکڕۆنەکانی وەرگیراویان لە هەمان کۆمەڵەدا (وەک ناسنامە و کۆدی پشتڕاستکردنەوە) دووبارە بەکار دەهێنێت، و کاتێک کڕیار پەیوەندی دەبڕێت یان کاتی چاوەڕوانی تێدەپەڕێت، ئۆتۆماتیکی کارە ناتەواوەکان هەڵدەوەشێنێتەوە.

وردەکارییەکانی پرۆتۆکۆلی پەیوەندیی ئۆنلاین لە [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) هەن، بنەمای خزمەتگوزاریی HTTP لە [http/srv](https://github.com/anydb-run/api/tree/main/http/srv) دیاری کراوە.

## نموونەی بەکارهێنان

لە `moon.pkg`دا هێنە ناوەوە:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

`RpcHandler` جێبەجێ بکە و وەک خزمەتگوزارییەکی HTTP پەیوەست بکە:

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
      // چەند بانگکردن لەناو هەمان کۆمەڵەدا ئەنجامی هەمان وەرگر هاوبەش دەکەن
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // دوای ڕاگەیاندنی `writes_head`، دەتوانرێت بە سەلامەتی سەری وەڵام و Cookie بنووسرێت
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

// بە ڕاوتەرەوە پەیوەست بکە و پارامەتەرەکانی کۆمەڵەکردن ڕێکبخە
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## ڕوونکردنەوەی ڕووکارەکان

### ڕێکخستنی خزمەتگوزاری و ڕێکخستنەکان

- `RpcHandler`: تایبەتمەندیی دابەشکردنی کۆتاییی لای خزمەتگوزارە، کە `func_meta(func_id)` و بانگکردنی ئەسینکڕۆنی `call(ctx, func_id, call_id, arg, tx)` لەخۆ دەگرێت
- `FuncMeta`: مێتاداتای ڕێکخستنی جێگیرەی فانکشنە، کە فیلدەکانی `is_stream`، `writes_head` و `name` لەخۆ دەگرێت؛ دەتوانرێت بە `FuncMeta::default()` بەهای بنەڕەتی دروست بکرێت
- `RpcConfig`: ڕێکخستنی سنووری کۆمەڵە و کاتی چاوەڕوانی، کە `batch_limit`، `max_arg_len`، `max_body_len`، `call_timeout_ms`، `stream_timeout_ms` و `head_barrier_timeout_ms` لەخۆ دەگرێت
- `RpcConfig::max_raw_len()`: سنووری سەرەوەی باایتی بۆدەی داواکاری، لەگەڵ تێچووی مێتاداتا، هەژمار دەکات
- `RpcService(handler, cfg?)`: `RpcHandler` دەپێچێتەوە وەک `@srv.Service` و داواکارییە کۆمەڵەییەکانی `PUT` وەردەگرێت و فریمەکان بە شێوەی ڕەوتی دەگەڕێنێتەوە
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: کاتی چاوەڕوانیی بنەڕەتی بۆ بەربەستی نووسینی سەری وەڵام بە میلی‌چرکە

### سیاقی کۆمەڵە و وەرگرەکان

- `Ctx(req, extra_li?, resp_headers?)`: سیاقی جێبەجێکردنی هاوبەش بۆ هەر داواکارییەکی کۆمەڵەیی HTTP
- `Ctx::extract(key, loader)`: بەپێی کلیلی جۆربەندیکراوی `ExtKey[T]`، لەناو هەمان کۆمەڵەدا تەنها جارێک `loader` جێبەجێ دەکات و ئەنجام یان هەڵەکەی کاش دەکات
- `ExtKey()`: کلیلی جۆری وەرگری کۆمەڵەیی جیهانی و یەکجاری تەرخان دەکات
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: سەری داواکاریی بنەڕەتی، ناوی دامەزراو، IPی کڕیار دوای شیکردنەوە، تایبەتمەندییەکانی داواکاری و گۆڕاوەکانی ژینگە دەخوێننەوە
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: بەپێی باایتی جۆر، بارگەی فراوانکراوی کۆمەڵە یان وەڵامی کۆدی پشتڕاستکردنەوە دەخوێننەوە
- `Ctx::resp_headers()`: کۆمەڵەی سەرەکانی وەڵام وەردەگرێت کە دوای ئازادکردنی بەربەستی نووسین دەنێردرێن
- `ClientIp` / `extract_client_ip(ctx)`: IPی کڕیار دەردەهێنن کە لەلایەن `@mw.RealIp` یان شیکردنەوەی ناونیشانی لای دژەوە دیاری کراوە؛ `to_string()` بۆ گۆڕینی بۆ زنجیرە بەکار دێت
- `SetHeader(ctx)`: ڕێگەکانی `set(name, value)` و `append(name, value)` بۆ نووسینی سەری وەڵام دابین دەکات
- `SetCookie(ctx)`: ڕێگەکانی `set(attr)`، `set_max(name, value, domain?)` و `del(name, domain?)` بۆ نووسینی `Set-Cookie` دابین دەکات

### فریمەکانی وەڵام و ناردنی ڕەوتی

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: فریمی دۆخی سەرکەوتوو و بەهای گەڕاوەی کۆدکراو بە `icode` دەنێرن
- `FrameTx::send_err(err)`: فریمی هەڵەی بەرهەم و بەهای هەڵەی کۆدکراو بە `icode` دەنێرێت
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: فریمی دۆخی دیاریکراوی پرۆتۆکۆل دەنێرن و بەربەستی نووسین ئۆتۆماتیکی ئازاد دەکەن
- `FrameTx::release_head()` / `FrameTx::is_closed()`: بەربەستی نووسین بە دەستی ئازاد دەکەن یان دەپشکنن کە ئایا کڕیار پەیوەندییەکەی بڕیوە
- `StreamTx(tx)`: نێرەری ڕەوتیی لای خزمەتگوزار بۆ `FrameTx` دەپێچێتەوە و ڕێگەکانی `send(item)`، `send_raw(payload)` و `is_closed()` دابین دەکات
- `StatusError`: هەڵەی دۆخی دروستکراو لەلایەن وەرگر یان لۆجیکی یارمەتیدەرەوە؛ `Status(@wire.State, Bytes)`، `from_state(state)`، `with_payload(state, val)` و `message()` لەخۆ دەگرێت
