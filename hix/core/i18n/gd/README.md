# hix/core

`hix` Prìomh-ùine-giùlain RPC an fhrithealaiche, os cionn de-chòdachadh iarrtasan buidhne, stiùireadh gairmean fo-chuideachaidh gu co-shìnte, agus na frèamaichean freagairt a sgrìobhadh air ais mar shruth ann an òrdugh an crìochnachaidh.

Leis a' bhac-sgrìobhaidh cheannasan an fhreagairt, co-òrnaichear `Set-Cookie` agus sgrìobhadh cheannasan an fhreagairt; le cache an co-thèacsaidh bhuidhne, ath-chleachdar toraidhean tarraing neo-cho-shìnte leithid dearbhadh is iuchraichean dearbhaidh taobh a-staigh an aon bhuidhne, agus cuiridh e às gu fèin-obrachail do ghnìomhan nach deach a chrìochnachadh ma bhris an neach-dèiligidh an ceangal no ma ruigeas e crìoch-ùine.

Faicear mìneachadh phròtacal conaltraidh air-loidhne ann an [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), agus bunait an t-seirbheis HTTP ann an [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Eisimpleir cleachdaidh

Thoir a-steach ann an `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Coilean `RpcHandler` agus ceangail e mar sheirbheis HTTP:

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
      // Bidh gairmean ioma-ùine taobh a-staigh an aon bhuidhne a' roinn an aon thoraidh bhon t-tarraingeach
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Às dèidh `writes_head` a sheòrsachadh, faodar ceannasan an fhreagairt agus Cookie a sgrìobhadh gu sàbhailte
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

// Ceangail ris an ruitheadair agus rèitich paramadairean a' phròiseas-buidhne
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Mìneachadh nan eadar-aghaidh

### Stiùiridh is rèiteachadh a' bhoilgein

- `RpcHandler`: comharra sgaoilidh puingean-deiridh an fhrithealaiche, a' gabhail a-steach `func_meta(func_id)` agus `call(ctx, func_id, call_id, arg, tx)` neo-cho-shìnte
- `FuncMeta`: meata-dàta staitigeach airson stiùiridh gnìomhan, a' gabhail a-steach raointean `is_stream`, `writes_head` agus `name`; faodar luach àbhaisteach a thogail le `FuncMeta::default()`
- `RpcConfig`: rèiteachadh airson crìochan buidhne is crìochan-ùine, a' gabhail a-steach `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` agus `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: àireamhachadh a' chrìoch as àirde ann am baithean airson corp an iarrtais, a' gabhail a-steach cosgais meata-dàta
- `RpcService(handler, cfg?)`: cuir `RpcHandler` ann am pasgan mar `@srv.Service`; gabhaidh e iarrtasan buidhne `PUT` agus tilleas e frèamaichean mar shruth
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: an crìoch-ùine àbhaisteach ann am millisecond airson feitheamh ri bac-sgrìobhaidh cheannasan an fhreagairt

### Co-theacsa buidhne is tarraingichean

- `Ctx(req, extra_li?, resp_headers?)`: co-theacsa giùlain a thathar a' roinn airson aon iarrtas buidhne HTTP
- `Ctx::extract(key, loader)`: airson an iuchair shònraichte `ExtKey[T]`, ruigidh e `loader` aon turas a-mhàin taobh a-staigh an aon bhuidhne agus stòras e an toradh no an mearachd anns a' cache
- `ExtKey()`: iuchair gun samhail san t-saoghal airson seòrsa tarraingiche buidhne
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: leugh ceannasan bunasach an iarrtais, an t-ainm-sàr-ùrlair, IP an neach-dèiligidh às dèidh a mhìneachadh, feartan an iarrtais agus caochladairean àrainneachd
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: leugh luchd leudachaidh buidhne no freagairtean dearbhaidh a rèir seòrsa baithean
- `Ctx::resp_headers()`: faigh cruinneachadh cheannasan an fhreagairt a thèid a chur às dèidh an bac-sgrìobhaidh a leigeil ma sgaoil
- `ClientIp` / `extract_client_ip(ctx)`: tarraing IP an neach-dèiligidh às dèidh mìneachadh le `@mw.RealIp` no seòladh an taobh eile; tionndaidh gu sreath le `to_string()`
- `SetHeader(ctx)`: solàraichear `set(name, value)` agus `append(name, value)` airson ceannasan an fhreagairt a sgrìobhadh
- `SetCookie(ctx)`: solàraichear `set(attr)`, `set_max(name, value, domain?)` agus `del(name, domain?)` airson `Set-Cookie` a sgrìobhadh

### Frèamaichean freagairt is cur an cèill mar shruth

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: cuir frèama staid soirbheachais agus luach tilleadh air a chòdachadh le `icode`
- `FrameTx::send_err(err)`: cuir frèama mhearachd gnothachais agus luach mhearachd air a chòdachadh le `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: cuir frèama staid a rèir a' phròtacail agus leig am bac-sgrìobhaidh ma sgaoil gu fèin-obrachail
- `FrameTx::release_head()` / `FrameTx::is_closed()`: leig am bac-sgrìobhaidh ma sgaoil gu làimh no dearbh an do bhris an neach-dèiligidh an ceangal
- `StreamTx(tx)`: pacaidh `FrameTx` mar sheòrsa cur an cèill srutha air an taobh fhrithealaiche; solàraichear `send(item)`, `send_raw(payload)` agus `is_closed()`
- `StatusError`: exception staid a thilgeas an tarraingiche no loidsig chuideachaidh; a' gabhail a-steach `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` agus `message()`
