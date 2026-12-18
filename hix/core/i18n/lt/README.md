# hix/core

`hix` serverio RPC pagrindinė vykdomoji aplinka, atsakinga už masinių užklausų dekodavimą, sinchroninius šalutinių iškvietimų planavimą ir atsakymo kadrų srautinį rašymą pagal užbaigimo tvarką.

Naudojant atsakymo antraščių rašymo barjerą koordinuojamas `Set-Cookie` ir atsakymo antraščių rašymas; masinio konteksto talpykloje pernaudojami to paties masinio paketo identifikavimo duomenys, patvirtinimo kodai ir kiti asinchroniškai išgauti rezultatai, o klientui nutraukus ryšį arba pasibaigus laukimo laikui nebaigti užduotys automatiškai atšaukiamos.

Tinklo ryšio protokolo specifikacija pateikta [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), o HTTP paslaugos pagrindas – [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Naudojimo pavyzdys

Įtraukite į `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Įgyvendinkite `RpcHandler` ir prijunkite kaip HTTP paslaugą:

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
      // Tame pačiame masiniame pakete daugiakartepi iškvietimai naudoja tuos pačius išgavimo rezultatus
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Paskelbus writes_head galima saugiai rašyti atsakymo antraštes ir slapukus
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

// Prijunkite prie maršrutizatoriaus ir sukonfigūruokite masinio apdorojimo parametrus
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Sąsajos aprašymas

### Paslaugos planavimas ir konfigūracija

- `RpcHandler`: serverio galinių taškų paskirstymo požymis, apimantis `func_meta(func_id)` ir asinchroninį `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: statiniai funkcijos planavimo metaduomenys, apimantys `is_stream`, `writes_head` ir `name` laukus; numatytas reikšmes galima sukurti naudojant `FuncMeta::default()`
- `RpcConfig`: masinio apdorojimo apribojimų ir laukimo laiko konfigūracija, apimanti `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` ir `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: apskaičiuoja didžiausią užklausos kūno baitų skaičių, įskaitant metaduomenų sąnaudas
- `RpcService(handler, cfg?)`: supakuoja `RpcHandler` į `@srv.Service`, priima `PUT` masines užklausas ir srautiniu būdu grąžina kadrus
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: numatytasis atsakymo antraščių rašymo barjero laukimo milisekundžių limitas

### Masinis kontekstas ir išgavikliai

- `Ctx(req, extra_li?, resp_headers?)`: vienos HTTP masinės užklausos bendra vykdymo aplinka
- `Ctx::extract(key, loader)`: pagal tipizuotą raktą `ExtKey[T]` tame pačiame masiniame pakete vieną kartą vykdo `loader`, o rezultatą arba klaidą įrašo į talpyklą
- `ExtKey()`: priskiria pasauliškai unikalų masinio išgavimo tipo raktą
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: skaito pagrindinės užklausos antraštes, domeno vardą, išanalizuotą kliento IP adresą, užklausos atributus ir aplinkos kintamuosius
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: pagal tipo baitus skaito masinio paketo papildomą naudą arba patvirtinimo kodo atsakymą
- `Ctx::resp_headers()`: gauna atsakymo antraščių rinkinį, kuris bus išsiųstas paleidus rašymo barjerą
- `ClientIp` / `extract_client_ip(ctx)`: išskiria kliento IP adresą, nustatytą naudojant `@mw.RealIp` arba priešingo galo adreso analizę; `to_string()` konvertuoja jį į eilutę
- `SetHeader(ctx)`: suteikia `set(name, value)` ir `append(name, value)` funkcijas atsakymo antraštėms rašyti
- `SetCookie(ctx)`: suteikia `set(attr)`, `set_max(name, value, domain?)` ir `del(name, domain?)` funkcijas `Set-Cookie` antraštėms rašyti

### Atsakymo kadrai ir srautinis siuntimas

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: siunčia sėkmingos būsenos kadrą ir `icode` koduotą grąžinamąją reikšmę
- `FrameTx::send_err(err)`: siunčia verslo klaidos kadrą ir `icode` koduotą klaidos reikšmę
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: siunčia nurodyto protokolo būsenos kadrą ir automatiškai išlaisvina rašymo barjerą
- `FrameTx::release_head()` / `FrameTx::is_closed()`: rankiniu būdu išlaisvina rašymo barjerą arba patikrina, ar klientas jau nutraukė ryšį
- `StreamTx(tx)`: supakuoja `FrameTx` į serverio srautinio siuntimo įrankį, suteikiantį `send(item)`, `send_raw(payload)` ir `is_closed()`
- `StatusError`: išgaviklio arba pagalbinės logikos išmetama būsenos išimtis, apimanti `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` ir `message()`
