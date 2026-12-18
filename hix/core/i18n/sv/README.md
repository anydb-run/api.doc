# hix/core

`hix` serverns RPC-kärn-runtime, ansvarig för att avkoda batchförfrågningar, schemalägga underanrop parallellt och skriva tillbaka svarsramar i ström i färdigställandeföljd.

Koordinerar `Set-Cookie`- och svarshuvudskrivning med en skrivbarriär i svarshuvudet, återanvänder resultat från asynkron extrahering av identitet, verifieringskoder m.m. inom samma batch via batchkontextcachelagret samt avbryter automatiskt ofullbordade uppgifter vid klientkoppling eller timeout.

Definitioner av kommunikationsprotokollet i produktion finns i [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), och HTTP-tjänstbasen i [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Användningsexempel

Importera i `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Implementera `RpcHandler` och montera som HTTP-tjänst:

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
      // Flera anrop inom samma batch delar resultatet från samma extraherare
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Efter deklaration av writes_head kan svarshuvuden och cookies skrivas säkert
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

// Montera på routern och konfigurera batchparametrar
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Gränssnittsbeskrivning

### Tjänstschema och konfiguration

- `RpcHandler`: Serverändpunktsdistributionsegenskap med `func_meta(func_id)` och asynkron `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: Statisk schemaläggningsmetadata för funktioner med fälten `is_stream`, `writes_head` och `name`; standardvärden skapas med `FuncMeta::default()`
- `RpcConfig`: Konfiguration för batchbegränsningar och timeouts med `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` och `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: Beräknar den maximala storleken i byte för begänsans kropp inklusive metadataoverhead
- `RpcService(handler, cfg?)`: Inkapslar `RpcHandler` som en `@srv.Service` som tar emot `PUT`-batchförfrågningar och returnerar ramar som en ström
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: Standardtimeout i millisekunder för väntan på skrivbarriären för svarshuvuden

### Batchkontext och extraherare

- `Ctx(req, extra_li?, resp_headers?)`: Exekveringskontext som delas av en enskild HTTP-batchförfrågan
- `Ctx::extract(key, loader)`: Utför `loader` endast en gång per batch för en typad nyckel `ExtKey[T]` och cachar resultatet eller felet
- `ExtKey()`: Allokera en globalt unik typnyckel för batchextraherare
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: Läs de underliggande begänsens huvuden, domän, upplöst klient-IP, begänsattribut och miljövariabler
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: Läs batchutökad nyttolast eller CAPTCHA-svar baserat på typbyte
- `Ctx::resp_headers()`: Hämta samlingen av svarshuvuden som skickas efter att skrivbarriären har släppts
- `ClientIp` / `extract_client_ip(ctx)`: Extrahera klient-IP:n upplöst via `@mw.RealIp` eller motpartens adress; `to_string()` konverterar till sträng
- `SetHeader(ctx)`: Tillhandahåller `set(name, value)` och `append(name, value)` för att skriva svarshuvuden
- `SetCookie(ctx)`: Tillhandahåller `set(attr)`, `set_max(name, value, domain?)` och `del(name, domain?)` för att skriva `Set-Cookie`

### Svarsramar och strömsändning

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: Skicka en ram med lyckat tillstånd samt ett returvärde kodat med `icode`
- `FrameTx::send_err(err)`: Skicka en ram med affärsfel samt ett felvärde kodat med `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: Skicka en ram med angivet protokolltillstånd och släpp automatiskt skrivbarriären
- `FrameTx::release_head()` / `FrameTx::is_closed()`: Släpp skrivbarriären manuellt eller kontrollera om klienten har kopplats bort
- `StreamTx(tx)`: Strömsändare på serversidan som inkapslar `FrameTx`, med `send(item)`, `send_raw(payload)` och `is_closed()`
- `StatusError`: Statusundantag som kastas av extraherare eller assisterande logik, med `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` och `message()`
