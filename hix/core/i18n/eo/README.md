# hix/core

`hix` servflanka RPC-ĉefa funkcitempa, respondeca por dekodado de amaspetoj, konkura programado de subvokoj kaj flu-skribo de respondkadroj laŭ kompletiga ordo.

Per skribbariero por respondkapoj ĝi kunordigas `Set-Cookie` kun la skribo de respondkapoj; per amasa-konteksta bufero ĝi reuzas asinkronajn eltirojn de identeco, kontrolkodo ktp. en la sama amaso; kaj aŭtomate nuligas neplenumitajn taskojn kiam la kliento interrompiĝas aŭ tempolimo finiĝas.

La difino de la reta komunikprotokolo troviĝas ĉe [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), kaj la HTTP-serva bazo ĉe [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Ekzemplo de uzo

Enkonduku en `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Realigu `RpcHandler` kaj montu ĝin kiel HTTP-servon:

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
      // Pluraj vokoj en la sama amaso dividas la saman eltiraĵon
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Post deklaro de writes_head oni povas sekure skribi respondkapojn kaj kukojn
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

// Montu al la rutigilo kaj agordu la amasajn parametrojn
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Interfaca priskribo

### Serva programado kaj agordo

- `RpcHandler`: karakterizaĵo por distribui servajn finpunktojn, enhavanta `func_meta(func_id)` kaj la asinkronan `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: statika programada metadato de funkcio, enhavanta la kampojn `is_stream`, `writes_head` kaj `name`; oni povas konstrui defaŭltan valoron per `FuncMeta::default()`
- `RpcConfig`: agordo pri amasaj limoj kaj tempolimoj, enhavanta `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` kaj `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: kalkulas la maksimuman bajtolimon de la petokorpo inkluzive de la metadatala kromŝarĝo
- `RpcService(handler, cfg?)`: envolvas `RpcHandler` en `@srv.Service`, akceptas amasajn `PUT`-petojn kaj flu-retenas kadrojn
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: la defaŭlta atendotempolimo en milisekundoj por la skribbariero de respondkapoj

### Amasa konteksto kaj eltirilo

- `Ctx(req, extra_li?, resp_headers?)`: plenuma konteksto komuna por unu HTTP-amaspeto
- `Ctx::extract(key, loader)`: laŭ tipigita ŝlosilo `ExtKey[T]` plenumas `loader` nur unufoje en la sama amaso kaj buferas la rezulton aŭ eraron
- `ExtKey()`: asignas tutmonde unikan ŝlosilon por la tipo de amasa eltirilo
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: legas la suban petokapon, domajnon, analizitan klientan IP-on, petajn atributojn kaj medikajn variablojn
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: laŭ tipo de bajtoj legas amasan kromŝarĝon aŭ respondon de kontrolkodo
- `Ctx::resp_headers()`: akiras la kolekton de respondkapoj, kiuj estos senditaj post liberigo de la skribbariero
- `ClientIp` / `extract_client_ip(ctx)`: eltiras la klientan IP-on analizitan per `@mw.RealIp` aŭ la adreso de la kontraŭa flanko; `to_string()` konvertas ĝin al ĉeno
- `SetHeader(ctx)`: provizas `set(name, value)` kaj `append(name, value)` por skribi respondkapojn
- `SetCookie(ctx)`: provizas `set(attr)`, `set_max(name, value, domain?)` kaj `del(name, domain?)` por skribi `Set-Cookie`

### Respondaj kadroj kaj flu-sendo

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: sendas sukcesan statkadron kaj la revenvaloron koditan per `icode`
- `FrameTx::send_err(err)`: sendas komercan erarkadron kaj la erarvaloron koditan per `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: sendas kadron kun specifita protokola stato kaj aŭtomate liberigas la skribbarieron
- `FrameTx::release_head()` / `FrameTx::is_closed()`: mane liberigas la skribbarieron aŭ kontrolas, ĉu la kliento jam interrompis la konekton
- `StreamTx(tx)`: envolvas `FrameTx` kiel servflankan flu-sendilon, provizante `send(item)`, `send_raw(payload)` kaj `is_closed()`
- `StatusError`: stato-ekcepto ĵetita de eltirilo aŭ helpa logiko, enhavanta `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` kaj `message()`
