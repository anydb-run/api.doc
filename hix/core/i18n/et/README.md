# hix/core

`hix` serveri RPC põhiline käituskeskkond vastutab partii päringute dekodeerimise, alamkõnede paralleelse planeerimise ning vastusekaadrite voogedastamise eest vastavalt lõpetamise järjekorrale.

Vastuse päiste kirjutamistõke abil koordineeritakse `Set-Cookie` ja vastuse päiste kirjutamist; partii konteksti vahemälus taaskasutatakse samas partii sees asünkroonselt väljastatud identiteedi, kontrollkoodi ja muude andmete tulemusi ning tühistatakse automaatselt lõpetamata ülesanded, kui klient katkestab ühenduse või aegub ooteaeg.

Veebikommunikatsiooni protokolli kirjeldus asub aadressil [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), HTTP-teenuse aluskiht aga aadressil [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Kasutusnäide

Impordi faili `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Rakenda `RpcHandler` ja kinnita see HTTP-teenusena:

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
      // Sama partii sees jagavad mitu kõnet sama väljavõtja tulemust
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Pärast writes_head deklareerimist saab ohutult kirjutada vastuse päiseid ja küpsiseid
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

// Kinnita ruuterile ja määra partitöötluse parameetrid
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Liidese kirjeldus

### Teenuse planeerimine ja konfigureerimine

- `RpcHandler`: serveripunkti jaotuse tunnus, mis sisaldab `func_meta(func_id)` ja asünkroonset `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: funktsiooni staatilise planeerimise metaandmed, mis sisaldavad väljasid `is_stream`, `writes_head` ja `name`; vaikimisi väärtuse saab luua `FuncMeta::default()` abil
- `RpcConfig`: partitöötluse piirangute ja aegumiste konfiguratsioon, mis sisaldab `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` ja `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: arvutab päringukeha suuruse ülemise piiri baitides koos metaandmete lisakuluga
- `RpcService(handler, cfg?)`: pakendab `RpcHandler` objekti `@srv.Service` vormingusse, võtab vastu `PUT`-partii päringuid ja edastab vastusekaadreid voogedastusena
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: vastuse päiste kirjutamistõkke vaikimisi ooteaeg millisekundites

### Partii kontekst ja väljavõtjad

- `Ctx(req, extra_li?, resp_headers?)`: ühe HTTP-partii päringu jaoks jagatav täitmiskontekst
- `Ctx::extract(key, loader)`: täidab tüüpitud võtme `ExtKey[T]` alusel `loader` funktsiooni samas partii sees ainult üks kord ning salvestab tulemuse või vea vahemällu
- `ExtKey()`: eraldab globaalselt unikaalse partii väljavõtja tüübivõtme
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: loevad alus-päringu päiseid, domeeni, analüüsitud kliendi IP-d, päringu atribuute ja keskkonnamuutujaid
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: loevad tüübipõhiste baitide alusel partii laiendatud koormust või kontrollkoodi vastust
- `Ctx::resp_headers()`: saavad vastuse päiste kogumi, mis saadetakse pärast kirjutamistõkke vabastamist
- `ClientIp` / `extract_client_ip(ctx)`: eraldavad kliendi IP, mis on määratud `@mw.RealIp` või vastaspoole aadressi analüüsi abil; `to_string()` teisendab selle stringiks
- `SetHeader(ctx)`: pakub meetodeid `set(name, value)` ja `append(name, value)` vastuse päiste kirjutamiseks
- `SetCookie(ctx)`: pakub meetodeid `set(attr)`, `set_max(name, value, domain?)` ja `del(name, domain?)` `Set-Cookie` kirjutamiseks

### Vastusekaadrid ja voogedastus

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: saadavad edukuse oleku kaadreid ja `icode`-koodiga tagastusväärtusi
- `FrameTx::send_err(err)`: saadavad teenindusvea kaadreid ja `icode`-koodiga veaväärtusi
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: saadavad määratud protokolli oleku kaadreid ning vabastavad automaatselt kirjutamistõkke
- `FrameTx::release_head()` / `FrameTx::is_closed()`: vabastavad kirjutamistõkke käsitsi või kontrollivad, kas klient on ühenduse katkestanud
- `StreamTx(tx)`: pakendab `FrameTx` serveri voogedastuse saatjaks, pakkudes meetodeid `send(item)`, `send_raw(payload)` ja `is_closed()`
- `StatusError`: väljavõtja või abiloogika esitatud olekuhäire, mis sisaldab `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` ja `message()`
