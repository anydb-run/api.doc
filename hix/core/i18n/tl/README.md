# hix/core

Ang server-side RPC core runtime ng `hix`, responsable sa pag-decode ng mga batch request, concurrent na pag-schedule ng mga subcall, at pag-stream back ng mga response frame ayon sa pagkakasunod-sunod ng pagkumpleto.

Pinag-uugnay ang pagsulat ng `Set-Cookie` at mga response header sa pamamagitan ng response head write barrier; ginagamit ang batch context cache upang muling gamitin ang mga resulta ng asynchronous na pagkuha tulad ng identity at verification code sa loob ng parehong batch, at awtomatikong kinakansela ang mga hindi pa tapos na gawain kapag naputol ang koneksyon ng client o nag-timeout.

Ang depinisyon ng online communication protocol ay nasa [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), at ang pundasyon ng HTTP service ay nasa [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Halimbawa ng paggamit

I-import sa `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

I-implement ang `RpcHandler` at i-mount bilang HTTP service:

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
      // Ang mga call sa loob ng parehong batch ay mabahagi ng iisang extractor result
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Pagkatapos ideklara ang writes_head, ligtas nang magsulat sa response header at Cookie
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

// I-mount sa router at i-configure ang mga batch processing parameter
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Mga detalye ng interface

### Pag-schedule at configuration ng service

- `RpcHandler`: isang trait para sa pag-distribute ng mga server endpoint, na kinabibilangan ng `func_meta(func_id)` at asynchronous na `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: static scheduling metadata para sa function, na may mga field na `is_stream`, `writes_head`, at `name`; maaaring gumamit ng `FuncMeta::default()` para bumuo ng default value
- `RpcConfig`: configuration para sa batch limit at timeout, na kinabibilangan ng `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms`, at `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: kinakalkula ang maximum na byte size ng request body kasama na ang metadata overhead
- `RpcService(handler, cfg?)`: i-wrap ang `RpcHandler` bilang `@srv.Service`, tumatanggap ng mga `PUT` batch request at nagbabalik ng mga frame nang stream-by-stream
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: default na timeout sa millisecond para sa paghihintay ng response head write barrier

### Batch context at extractor

- `Ctx(req, extra_li?, resp_headers?)`: execution context na pinagsasaluhan ng isang HTTP batch request
- `Ctx::extract(key, loader)`: gamit ang typed key na `ExtKey[T]`, isang beses lang isinasagawa ang `loader` sa loob ng parehong batch at ini-cache ang resulta o error
- `ExtKey()`: naglalaan ng isang globally unique na type key para sa batch extractor
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: nagbabasa ng mga underlying request header, domain name, na-resolve na client IP, request attributes, at environment variables
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: nagbabasa ng batch extension payload o sagot sa verification code ayon sa type byte
- `Ctx::resp_headers()`: kinukuha ang koleksyon ng mga response header na ipapadala pagkatapos mailabas ang write barrier
- `ClientIp` / `extract_client_ip(ctx)`: kinukuha ang client IP na na-extract sa pamamagitan ng `@mw.RealIp` o sa remote address; ginagawang string gamit ang `to_string()`
- `SetHeader(ctx)`: nagbibigay ng `set(name, value)` at `append(name, value)` para magsulat sa response header
- `SetCookie(ctx)`: nagbibigay ng `set(attr)`, `set_max(name, value, domain?)`, at `del(name, domain?)` para magsulat ng `Set-Cookie`

### Mga response frame at stream sending

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: nagpapadala ng success status frame at ng return value na naka-encode sa `icode`
- `FrameTx::send_err(err)`: nagpapadala ng business error frame at ng error value na naka-encode sa `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: nagpapadala ng partikular na protocol status frame at awtomatikong naglalabas ng write barrier
- `FrameTx::release_head()` / `FrameTx::is_closed()`: manu-manong paglabas ng write barrier o pagsubaybay kung naputol na ang koneksyon ng client
- `StreamTx(tx)`: isang server-side stream sender na nagwa-wrap sa `FrameTx`, na nagbibigay ng `send(item)`, `send_raw(payload)`, at `is_closed()`
- `StatusError`: isang status exception na inilalabas ng extractor o auxiliary logic, na kinabibilangan ng `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)`, at `message()`
