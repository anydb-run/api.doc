# hix/core

`hix` je jedro RPC-časa izvajanja na strežniku, ki dekodira množične zahtevke, vzporedno razporeja podklice in po vrstnem redu zaključka pretokovno zapiše odzivne okvirje.

Z zapornico za pisanje odzivnih glav usklajuje pisanje `Set-Cookie` in odzivnih glav, s predpomnilnikom množičnega konteksta ponovno uporabi rezultate asinhronega pridobivanja identitete, potrditvenih kod in podobnih podatkov znotraj iste množice ter ob odklopu odjemalca ali prekoračitvi roka samodejno prekine nedokončane naloge.

Podrobnosti protokola za proizvodno komunikacijo so v [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), osnova HTTP-storitve pa v [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Primer uporabe

Uvoz v `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Implementacija `RpcHandler` in povezava kot HTTP-storitev:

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
      // Več klicev znotraj iste množice deli isti rezultat pridobivalnika
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Po deklaraciji writes_head lahko varno pišemo v odzivne glave in piškotke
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

// Povezava z usmerjevalnikom in nastavitev parametrov množične obdelave
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Opis vmesnikov

### Razporejanje in konfiguracija storitve

- `RpcHandler`: značilnost razdeljevanja končnih točk na strežniku, ki vključuje `func_meta(func_id)` in asinhroni `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: statični metapodatki za razporejanje funkcij s polji `is_stream`, `writes_head` in `name`; privzeto vrednost ustvarimo z `FuncMeta::default()`
- `RpcConfig`: konfiguracija množičnih omejitev in časovnih limitov z `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` in `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: izračuna zgornjo mejo bajtov zahtevkovnega telesa vključno z nadgradnjo metapodatkov
- `RpcService(handler, cfg?)`: ovije `RpcHandler` v `@srv.Service`, sprejema množične zahtevke HTTP metode `PUT` in vrne okvirje v pretoku
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: privzeti časovni limit v milisekundah za čakanje na zapornico za pisanje odzivnih glav

### Množični kontekst in pridobivalniki

- `Ctx(req, extra_li?, resp_headers?)`: izvršilni kontekst, ki ga deli en sam množični HTTP-zahtevek
- `Ctx::extract(key, loader)`: za tipizirani ključ `ExtKey[T]` enkrat izvede `loader` znotraj iste množice in predpomni rezultat ali napako
- `ExtKey()`: dodeli globalno edinstven tipski ključ množičnega pridobivalnika
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: branje osnovnih zahtevkovnih glav, domene, razčlenjenega IP-ja odjemalca, zahtevkovnih lastnosti in spremenljivk okolja
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: branje množične razširjene obremenitve ali odgovora na potrditveno kodo po tipiziranih bajtih
- `Ctx::resp_headers()`: vrne zbirko odzivnih glav, ki bodo poslane po sprostitvi zapornice za pisanje
- `ClientIp` / `extract_client_ip(ctx)`: izvleče IP-je odjemalca, določen z `@mw.RealIp` ali razčlenjen z naslova nasprotne strani; `to_string()` ga pretvori v niz
- `SetHeader(ctx)`: zagotavlja `set(name, value)` in `append(name, value)` za pisanje v odzivne glave
- `SetCookie(ctx)`: zagotavlja `set(attr)`, `set_max(name, value, domain?)` in `del(name, domain?)` za pisanje `Set-Cookie`

### Odzivni okvirji in pošiljanje v pretoku

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: pošljeta okvir uspešnega stanja oziroma vrnjeno vrednost, kodirano z `icode`
- `FrameTx::send_err(err)`: pošlje okvir poslovne napake z vrednostjo napake, kodirano z `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: pošljeta okvir določenega protokolskega stanja in samodejno sprostita zapornico za pisanje
- `FrameTx::release_head()` / `FrameTx::is_closed()`: ročno sprosti zapornico za pisanje oziroma preveri, ali se je odjemalec že odklopil
- `StreamTx(tx)`: strežniški pošiljalec v pretoku, ki ovije `FrameTx` in zagotavlja `send(item)`, `send_raw(payload)` in `is_closed()`
- `StatusError`: izjema stanja, ki jo sprožijo pridobivalniki ali pomožna logika; vključuje `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` in `message()`
