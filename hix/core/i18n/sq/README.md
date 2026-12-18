# hix/core

`hix` është bërthama runtime RPC e serverit, përgjegjëse për dekodimin e kërkesave në grup, planifikimin e njëkohshëm të nënthirrjeve dhe kthimin me transmetim të kornizave të përgjigjes sipas rendit të përfundimit.

Koordinon shkrimin e `Set-Cookie` dhe të kokave të përgjigjes përmes një barriere shkrimi të kokave të përgjigjes, ripërdor përmes ruajtjes në kontekstin e grupit rezultatet e nxjerrjes asinkrone si identiteti dhe kodi i verifikimit brenda të njëjtit grup, dhe anulon automatikisht detyrat e papërfunduara kur klienti shkëputet ose kur skadon koha.

Përkufizimi i protokollit të komunikimit në linjë gjendet te [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), ndërsa baza e shërbimit HTTP gjendet te [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Shembull përdorimi

Importohet në `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Implemento `RpcHandler` dhe montoje si shërbim HTTP:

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
      // Thirrjet e shumta brenda të njëjtit grup ndajnë të njëjtin rezultat të nxjerrësit
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Pas deklarimit të writes_head, mund të shkruash me siguri kokat e përgjigjes dhe cookie-t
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

// Montohet te ruteri dhe konfigurohen parametrat e përpunimit në grup
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Dokumentimi i ndërfaqes

### Planifikimi dhe konfigurimi i shërbimit

- `RpcHandler`: tipari i shpërndarjes së pikave fundore të shërbimit, përmban `func_meta(func_id)` dhe `call(ctx, func_id, call_id, arg, tx)` asinkrone
- `FuncMeta`: metadatat statike të planifikimit të funksionit, përmban fushat `is_stream`, `writes_head` dhe `name`; vlerat e paracaktuara mund të ndërtohen me `FuncMeta::default()`
- `RpcConfig`: konfigurimi i kufizimeve të grupit dhe i afateve kohore, përmban `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` dhe `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: llogarit kufirin maksimal në bajt të trupit të kërkesës, duke përfshirë shpenzimet e metadatave
- `RpcService(handler, cfg?)`: mbështjell `RpcHandler` si `@srv.Service`, pranon kërkesa në grup me `PUT` dhe kthen kornizat me transmetim
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: numri i milisekondave të paracaktuara për pritjen e barrierës së shkrimit të kokave të përgjigjes

### Konteksti i grupit dhe nxjerrësit

- `Ctx(req, extra_li?, resp_headers?)`: konteksti i ekzekutimit të përbashkët për një kërkesë të vetme HTTP në grup
- `Ctx::extract(key, loader)`: sipas çelësit të tipizuar `ExtKey[T]`, ekzekuton `loader` vetëm një herë brenda të njëjtit grup dhe ruan rezultatin ose gabimin
- `ExtKey()`: cakton një çelës tipi globalisht unik për nxjerrësin e grupit
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: lexon kokat e kërkesës bazë, emrin e domenit, IP-në e klientit të zgjidhur, atributet e kërkesës dhe variablat e mjedisit
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: lexon ngarkesën e zgjerimit të grupit ose përgjigjen e kodit të verifikimit sipas bajtit të tipit
- `Ctx::resp_headers()`: merr grupin e kokave të përgjigjes që do të dërgohen pas lëshimit të barrierës së shkrimit
- `ClientIp` / `extract_client_ip(ctx)`: nxjerr IP-në e klientit të zgjidhur përmes `@mw.RealIp` ose adresës së palës tjetër; `to_string()` e kthen në varg teksti
- `SetHeader(ctx)`: ofron `set(name, value)` dhe `append(name, value)` për të shkruar kokat e përgjigjes
- `SetCookie(ctx)`: ofron `set(attr)`, `set_max(name, value, domain?)` dhe `del(name, domain?)` për të shkruar `Set-Cookie`

### Kornizat e përgjigjes dhe dërgimi me transmetim

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: dërgon kornizën e statusit të suksesit dhe vlerën e kthyer të koduar me `icode`
- `FrameTx::send_err(err)`: dërgon kornizën e gabimit të biznesit dhe vlerën e gabimit të koduar me `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: dërgon kornizën me statusin e specifikuar të protokollit dhe lëshon automatikisht barrierën e shkrimit
- `FrameTx::release_head()` / `FrameTx::is_closed()`: lëshon manualisht barrierën e shkrimit ose kontrollon nëse klienti është shkëputur tashmë
- `StreamTx(tx)`: dërgues transmetimi në anën e serverit që mbështjell `FrameTx`, ofron `send(item)`, `send_raw(payload)` dhe `is_closed()`
- `StatusError`: përjashtim statusi i hedhur nga nxjerrësit ose logjika ndihmëse, përmban `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` dhe `message()`
