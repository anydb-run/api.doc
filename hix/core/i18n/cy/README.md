# hix/core

`hix` craidd gweithrediad RPC gweinydd, sy’n gyfrifol am ddekodeu caisynnau swmp, trefnu galwadau isel yn gyfochrog ac ysgrifennu ffrâmau ymateb yn llifol yn ôl y dreflen gwblhau.

Trwy rwystr ysgrifennu pen ymateb, mae’n cydgysylltu `Set-Cookie` ag ysgrifennu pen ymateb; trwy storio cyswllt swmp, mae’n aildefnyddio canlyniadau casglu asincronaidd fel manylion adnabod a chodau cadarnhau o fewn yr un swmp, ac yn canslo tasgau heb eu cwblhau’n awtomatig pan fydd y cleient yn torri cysylltiad neu’n mynd heibio’r amser terfyn.

Gweler [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) am ddiffiniad y protocol cyfathrebu ar-lein, a [http/srv](https://github.com/anydb-run/api/tree/main/http/srv) am sylfaen y gwasanaeth HTTP.

## Enghraifft defnydd

Mewn `moon.pkg`, mewnblaniwch:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Gwireddwch `RpcHandler` a’i glymu fel gwasanaeth HTTP:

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
      // Mae galwadau aml o fewn yr un swmp yn rhannu’r un ganlyniad casglu
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Ar ôl datgan `writes_head`, gellir ysgrifennu pen ymateb a Chwcis yn ddiogel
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

// Clymu i’r llwybrydd a chyflwyno’r paramedrau prosesu swmp
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Disgrifiad rhyngwyneb

### Trefnu a chyflwyno’r gwasanaeth

- `RpcHandler`: nodwedd dosbarthu pwyntiau terfyn gweinydd, sy’n cynnwys `func_meta(func_id)` a `call(ctx, func_id, call_id, arg, tx)` asincronaidd
- `FuncMeta`: metaddata trefnu statig ffwythiant, sy’n cynnwys meysydd `is_stream`, `writes_head` a `name`; gellir defnyddio `FuncMeta::default()` i lunio gwerthoedd rhagosodedig
- `RpcConfig`: cyflwyno cyfyngiadau swmp ac amseroedd terfyn, gan gynnwys `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` a `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: cyfrifo’r terfyn uchaf ar fêts corff y cais, gan gynnwys y gost ychwanegol metaddata
- `RpcService(handler, cfg?)`: pecynnu `RpcHandler` fel `@srv.Service`, gan dderbyn caisynnau swmp `PUT` ac yn dychwelyd ffrâmau yn llifol
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: yr amser terfyn rhagosodedig mewn milieiliadau ar gyfer aros am rwystr ysgrifennu pen ymateb

### Cyswllt swmp a chasglwr

- `Ctx(req, extra_li?, resp_headers?)`: cyswllt gweithredu a rennir gan un cais swmp HTTP
- `Ctx::extract(key, loader)`: yn unig unwaith o fewn yr un swmp, yn gweithredu `loader` yn ôl allwedd wedi’i theipio `ExtKey[T]` ac yn storio’r canlyniad neu’r camgymeriad
- `ExtKey()`: neilltuo allwedd unigryw fyd-eang ar gyfer math casglwr swmp
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: darllen pen y cais gwaelodol, enw parth, IP cleient wedi’i ddehongli, priodoleddau’r cais a chymenyddion amgylchedd
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: darllen llwyth ychwanegol swmp neu ateb cod cadarnhau yn ôl math baid
- `Ctx::resp_headers()`: cael y casgliad o benau ymateb a fydd yn cael eu hanfon ar ôl rhyddhau’r rwystr ysgrifennu
- `ClientIp` / `extract_client_ip(ctx)`: tynnu IP y cleient wedi’i bennu gan `@mw.RealIp` neu drwy ddehongli cyfeiriad y gwrthwynebydd; troswch i ddellten â `to_string()`
- `SetHeader(ctx)`: darparu `set(name, value)` a `append(name, value)` i ysgrifennu penau ymateb
- `SetCookie(ctx)`: darparu `set(attr)`, `set_max(name, value, domain?)` a `del(name, domain?)` i ysgrifennu `Set-Cookie`

### Ffrâmau ymateb a hanfu yn llifol

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: anfon ffrâm statws llwyddiannus a gwerth dychwelyd wedi’i godio â `icode`
- `FrameTx::send_err(err)`: anfon ffrâm camgymeriad busnes a gwerth camgymeriad wedi’i godio â `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: anfon ffrâm statws protocol benodol a rhyddhau’r rwystr ysgrifennu’n awtomatig
- `FrameTx::release_head()` / `FrameTx::is_closed()`: rhyddhau’r rwystr ysgrifennu’n ddwylo neu ganfod a yw’r cleient wedi torri cysylltiad
- `StreamTx(tx)`: pecynnu `FrameTx` fel anfonwr llifol gweinydd, gan ddarparu `send(item)`, `send_raw(payload)` a `is_closed()`
- `StatusError`: eithriad statws a daflir gan y casglwr neu gan rhanbarth cymorth, sy’n cynnwys `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` a `message()`
