# hix/core

`hix` zerbitzariko RPCren funtsezko exekuzio-sistema da; eskaera multzoak deskodetu, azpideialdiak aldi berean programatu eta osatzearen arabera erantzun-eremuak korrontean itzultzen ditu.

Erantzun-buruen idazte-blokeoaren bidez `Set-Cookie` eta erantzun-buruen idazketa koordinatzen ditu; eskaera-multzo bereko identitate- eta egiaztapen-kodearen antzeko emaitza asinkronoak berrerabiltzeko, testuinguru multzokako memoria erabiltzen du; eta bezeroa deskonektatzen denean edo denbora-muga gainditzen denean, amaitu gabeko zereginak automatikoki bertan behera uzten ditu.

Lineako komunikazio-protokoloaren definizioa [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) helbidean dago; HTTP zerbitzuen oinarria, berriz, [http/srv](https://github.com/anydb-run/api/tree/main/http/srv) helbidean.

## Erabilera-adibidea

`moon.pkg` fitxategian inportatu:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

`RpcHandler` implementatu eta HTTP zerbitzu gisa muntatu:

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
      // Eskaera-multzo bereko hainbat deialdik hartzaile beraren emaitza partekatzen dute
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // writes_head adierazita, erantzun-buruak eta Cookieak segurtasunez idatz daitezke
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

// Eruteroari muntatu eta prozesamendu multzoko parametroak konfiguratu
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Interfazeen deskribapena

### Zerbitzuen programazioa eta konfigurazioa

- `RpcHandler`: zerbitzariko puntuaren banaketa-ezaugarria; `func_meta(func_id)` eta `call(ctx, func_id, call_id, arg, tx)` deialdi asinkronoa barne hartzen ditu
- `FuncMeta`: funtzioaren programazio-estatikoko metadatuak; `is_stream`, `writes_head` eta `name` eremuak ditu, eta `FuncMeta::default()` bidez balio lehenetsiak sortu daitezke
- `RpcConfig`: prozesamendu multzoko mugak eta denbora-mugak; `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` eta `head_barrier_timeout_ms` barne hartzen ditu
- `RpcConfig::max_raw_len()`: metadatu-gehigarriak barne hartuta, eskaera-gorputzaren byte kopuruaren muga goiena kalkulatzen du
- `RpcService(handler, cfg?)`: `RpcHandler`-a `@srv.Service` gisa bildu egiten du; eskaera multzoko `PUT` eskaerak jasotzen ditu eta eremuak korrontean itzultzen ditu
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: erantzun-buruak idazteko blokeoaren lehenetsitako itxaron-denbora, milisegundotan

### Testuinguru multzokoa eta hartzailea

- `Ctx(req, extra_li?, resp_headers?)`: HTTP eskaera multzoko bakoitzak partekatzen duen exekuzio-testuingurua
- `Ctx::extract(key, loader)`: `ExtKey[T]` mot
- `ExtKey()`: kanpo mailako bakartu den multzoko erauzkailu mota-gakoa esleitzen du
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: oinarrizko eskaera-buruak, domeinua, deskonposatutako bezero IPa, eskaeraren ezaugarriak eta ingurune-aldagaiak irakurtzen ditu
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: mota-biteen arabera multzoko gehigarri-gehiketa karga edo CAPTCHA erantzuna irakurtzen du
- `Ctx::resp_headers()`: idazteko hesia askatu ondoren bidaliko diren erantzun-buru multzoa lortzen du
- `ClientIp` / `extract_client_ip(ctx)`: `@mw.RealIp` edo urruneko helbidearen bidez deskonposatutako bezero IPa ateratzen du; `to_string()` bidez kate bihurtzen da
- `SetHeader(ctx)`: erantzun-buruak idazteko `set(name, value)` eta `append(name, value)` eskaintzen ditu
- `SetCookie(ctx)`: `Set-Cookie` idazteko `set(attr)`, `set_max(name, value, domain?)` eta `del(name, domain?)` eskaintzen ditu

### Erantzun-framesak eta fluxu bidezko bidalketa

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: arrakasta-egoera framesa eta `icode` bidez kodetutako itzuli-balioa bidaltzen ditu
- `FrameTx::send_err(err)`: negozio-errore framesa eta `icode` bidez kodetutako errore-balioa bidaltzen du
- Bidaltzen du zehaztutako protokolo-egoera framesa eta automatikoki askatzen du idazteko hesia
- `FrameTx::release_head()` / `FrameTx::is_closed()`: idazteko hesia eskuz askatzen du edo egiaztatzen du bezeroa deskonektatu den
- `StreamTx(tx)`: `FrameTx` zerbitzariaren fluxu-bidaltzailea bildu egiten du; `send(item)`, `send_raw(payload)` eta `is_closed()` eskaintzen ditu
- Erauzkailuak edo laguntza-logikak jaurtitako egoera-irregularra da; barne hartzen ditu `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` eta `message()`
