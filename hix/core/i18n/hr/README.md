# hix/core

`hix` – središnji poslužiteljski runtime za RPC, zadužen za dekodiranje grupnih zahtjeva, konURRENTNO raspoređivanje podpoziva i strimsko pisanje okvira odgovora u redu dovršavanja.

Putem barijere pisanja glave odgovora usklađuje zapis `Set-Cookie` s pisanjem glave odgovora, putem keširanja u grupnom kontekstu ponovno koristi asinkrone rezultate ekstrakcije identiteta, kodova za potvrdu i sličnih unutar iste grupe, a automatski ukida nedovršene zadatke pri prekidanju veze klijenta ili isteku vremena.

Definicije protokolâ za online komunikaciju potražite u [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), a temelj HTTP posluživanja u [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Primjer korištenja

Uvoz u `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Implementacija `RpcHandler` i registracija kao HTTP usluga:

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
      // Više poziva unutar iste grupe dijeli isti rezultat ekstraktora
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Nakon deklaracije writes_head-a sigurno se može pisati u glavu odgovora i Cookie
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

// Registracija u usmjerivač i konfiguracija parametra grupne obrade
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Opis sučelja

### Raspoređivanje i konfiguracija usluge

- `RpcHandler`: svojstvo distribucije poslužiteljskih krajnjih točaka, uključuje `func_meta(func_id)` i asinkroni `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: statički podaci o raspoređivanju funkcije, uključuje polja `is_stream`, `writes_head` i `name`, zadanu vrijednost izradi se pomoću `FuncMeta::default()`
- `RpcConfig`: ograničenja za grupne zahtjeve i konfiguracija isteka vremena, uključuje `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` i `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: izračunava gornju granicu bajtova tijela zahtjeva uključujući prekomjere metapodataka
- `RpcService(handler, cfg?)`: omotava `RpcHandler` u `@srv.Service`, prima `PUT` grupne zahtjeve i strimski vraća okvire
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: zadano vrijeme čekanja u milisekundama za barijeru pisanja glave odgovora

### Grupni kontekst i ekstraktor

- `Ctx(req, extra_li?, resp_headers?)`: kontekst izvršavanja koji se dijeli unutar jednog HTTP grupnog zahtjeva
- `Ctx::extract(key, loader)`: prema tipiziranom ključu `ExtKey[T]` izvođa `loader` samo jednom unutar iste grupe i kešira rezultat ili grešku
- `ExtKey()`: dodjeljuje globalno jedinstveni tip ključa grupnog ekstraktora
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: čitanje donjejske glave zahtjeva, domene, riješenog IP-a klijenta, svojstava zahtjeva i varijabli okruženja
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: čitanje proširenog grupnog opterećenja ili koda za potvrdu prema bajtu tipa
- `Ctx::resp_headers()`: dohvaćanje skupa glava odgovora koje će biti emitirane nakon oslobađanja barijere pisanja
- `ClientIp` / `extract_client_ip(ctx)`: ekstrakcija IP-a klijenta riješenog putem `@mw.RealIp` ili adresi udarne strane, `to_string()` pretvara u nisku
- `SetHeader(ctx)`: pruža `set(name, value)` i `append(name, value)` za pisanje u glavu odgovora
- `SetCookie(ctx)`: pruža `set(attr)`, `set_max(name, value, domain?)` i `del(name, domain?)` za pisanje u `Set-Cookie`

### Okviri odgovora i strimsko slanje

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: slanje okvira stanja uspjeha i vraćene vrijednosti kodirane s `icode`
- `FrameTx::send_err(err)`: slanje okvira poslovne greške i vrijednosti greške kodirane s `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: slanje okvira navedenog stanja protokola i automatsko oslobađanje barijere pisanja
- `FrameTx::release_head()` / `FrameTx::is_closed()`: ručno oslobađanje barijere pisanja ili detekcija je li klijent prekinuo vezu
- `StreamTx(tx)`: poslužiteljski strimski slalac koji omotava `FrameTx`, pruža `send(item)`, `send_raw(payload)` i `is_closed()`
- `StatusError`: statusna iznimka koju bacaju ekstraktori ili pomoćna logika, uključuje `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` i `message()`
