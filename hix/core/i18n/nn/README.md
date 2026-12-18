# hix/core

`hix`-kjernekøyrerunet for RPC-tenester på serversida, som handterer avkoding av batchforespurnader, samtidig planlegging av underkall og strøymingsskriving av svarrammer i ferdigstillingsrekkjefølgje.

Koordinerer skriving av `Set-Cookie` og svarhovud gjennom ein skrivesperre for svarhovud, gjenbrukar resultat frå asynkron henting av identitet, verifikasjonskodar og liknande innan same batch gjennom ein batchkontekst-cache, og avbryt automatisk uferdige oppgåver når klienten koplar frå eller tidslimiten blir nådd.

Spesifikasjonen for kommunikasjonsprotokollen i produksjon finn du i [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), medan HTTP-grunnlaget for tenesta finn du i [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Brukardøme

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Implementer `RpcHandler` og knyt han til ein HTTP-tjeneste:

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
      // Fleire kall innan same batch deler resultatet frå same hentar
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Etter at writes_head er deklarert, kan du trygt skrive svarhovud og informasjonskapslar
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

// Knytt til ruteren og konfigurer batchparametrane
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Grensesnittsdokumentasjon

### Tenesteplanlegging og konfigurasjon

- `RpcHandler`: Kjenneteikn for distribusjon av serverpunkt, med `func_meta(func_id)` og det asynkrone `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: Statisk planleggingsmetadata for funksjonar, med felta `is_stream`, `writes_head` og `name`. Du kan opprette standardverdiane med `FuncMeta::default()`
- `RpcConfig`: Konfigurasjon for batchgrenser og tidslimar, med `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` og `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: Reknar ut den øvste storleiken i byte for forespurnadsinnhaldet, inkludert metadataoverhead
- `RpcService(handler, cfg?)`: Pakkar `RpcHandler` inn i ein `@srv.Service` som tek imot `PUT`-batchforespurnader og sender svarrammer strøymingsvis
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: Standard tidslimitt i millisekund for venting på skrivesperra for svarhovud

### Batchkontekst og hentarar

- `Ctx(req, extra_li?, resp_headers?)`: Utføringskonteksten som blir delt av éi HTTP-batchforespurnad
- `Ctx::extract(key, loader)`: Utfører `loader` berre éin gong innan same batch etter den typa-spesifiserte nøkkelen `ExtKey[T]`, og cachar resultatet eller feilen
- `ExtKey()`: Tildeler ein globalt unik nøkkel for typen til ein batchhentar
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: Les underliggjande forespurnadshovud, domene, den analyserte klient-IP-adressa, forespurnadseigenskapar og miljøvariablar
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: Les batchutvidingsdata eller svaret på ein verifikasjonskode etter typebyte
- `Ctx::resp_headers()`: Hentar samlinga med svarhovud som blir sendt etter at skrivesperra blir sleppt
- `ClientIp` / `extract_client_ip(ctx)`: Hentar klient-IP-adressa etter behandling med `@mw.RealIp` eller analysing av motpartadressa; konverter til streng med `to_string()`
- `SetHeader(ctx)`: Tilbyr `set(name, value)` og `append(name, value)` for å skrive svarhovud
- `SetCookie(ctx)`: Tilbyr `set(attr)`, `set_max(name, value, domain?)` og `del(name, domain?)` for å skrive `Set-Cookie`

### Svarrammer og strøymingssending

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: Sender ei ramme med suksessstatus og ein returverdi kodet med `icode`
- `FrameTx::send_err(err)`: Sender ei ramme med forretningsfeil og ein feilverdi kodet med `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: Sender ei ramme med den oppgitte protokollstatusen og slepper automatisk skrivesperra
- `FrameTx::release_head()` / `FrameTx::is_closed()`: Slepp skrivesperra manuelt eller sjekk om klienten allereie har kopla frå
- `StreamTx(tx)`: Pakkar `FrameTx` som ein strøymingssendar på serversida og tilbyr `send(item)`, `send_raw(payload)` og `is_closed()`
- `StatusError`: Ein tilstandsunntaking som blir kasta av hentarar eller hjelpe-logikk, med `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` og `message()`
