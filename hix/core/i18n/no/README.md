# hix/core

`hix` serverens RPC-kjernekjøretid, som dekodder batchforespørsler, planlegger underanrop parallelt og skriver tilbake svarrammer strømvis i ferdigstillingsrekkefølge.

Koordinerer innskriving av `Set-Cookie` og responshoder ved hjelp av en skrivebarriere for responshoder, gjenbruker asynkront hentede resultater som identitet og verifikosjonskoder innenfor samme batch gjennom en batchkontekstbuffer, og avbryter automatisk ufullførte oppgaver når klienten kobler fra eller timeout oppnås.

Spesifikasjonen for kommunikasjonsprotokollen i produksjon finnes i [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), mens HTTP-tjenestebasen finnes i [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Bruksempel

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Implementer `RpcHandler` og koble den til en HTTP-tjeneste:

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
      // Flere anrop innenfor samme batch deler resultatet fra samme ekstraktor
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Etter at writes_head er deklarert kan responshoder og cookies skrives trygt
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

// Koble til ruteren og konfigurer batchparametrene
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Grensesnittsdokumentasjon

### Tjenesteplanlegging og -konfigurasjon

- `RpcHandler`: Kjennetegner distribusjonen av serverpunkter og omfatter `func_meta(func_id)` samt det asynkrone `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: Statisk planleggingsmetadata for funksjoner, med feltene `is_stream`, `writes_head` og `name`. Standardverdier kan opprettes med `FuncMeta::default()`
- `RpcConfig`: Konfigurasjon for batchbegrensninger og timeouts, med `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` og `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: Beregner den øvre grensen for forespørselsinnholdet i byte, inkludert metadataoverhead
- `RpcService(handler, cfg?)`: Pakker `RpcHandler` inn i en `@srv.Service` som tar imot `PUT`-batchforespørsler og returnerer rammer strømvis
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: Standard timeout i millisekunder for venting på skrivebarrieren for responshoder

### Batchkontekst og ekstraktor

- `Ctx(req, extra_li?, resp_headers?)`: En delte kjørekontekst for én HTTP-batchforespørsel
- `Ctx::extract(key, loader)`: Utfører `loader` bare én gang per batch basert på den typede nøkkelen `ExtKey[T]`, og bufrer resultatet eller feilen
- `ExtKey()`: Tildeler en globalt unik nøkkel for batchekstraktortypen
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: Les den underliggende forespørselen, hodefeltene, vertsnavnet, den analyserte klient-IP-adressen, forespørselsattributtene og miljøvariablene
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: Les batchutvidelseslasten eller svaret på verifikosjonskoden basert på typebyte
- `Ctx::resp_headers()`: Hent samlingen av responshoder som sendes etter at skrivebarrieren er frigitt
- `ClientIp` / `extract_client_ip(ctx)`: Hent klient-IP-adressen etter behandling med `@mw.RealIp` eller analyse av motpartens adresse. Konverter til en streng med `to_string()`
- `SetHeader(ctx)`: Tilbyr `set(name, value)` og `append(name, value)` for å skrive responsheaderer
- `SetCookie(ctx)`: Tilbyr `set(attr)`, `set_max(name, value, domain?)` og `del(name, domain?)` for å skrive `Set-Cookie`

### Responsrammer og strømvis sending

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: Sender en vellykket statusramme og en `icode`-kodet returverdi
- `FrameTx::send_err(err)`: Sender en forretningsfeilramme og en `icode`-kodet feilverdi
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: Sender en protokollspesifikk statusramme og frigjør automatisk skrivebarrieren
- `FrameTx::release_head()` / `FrameTx::is_closed()`: Frigjør skrivebarrieren manuelt eller kontrollerer om klienten allerede har koblet fra
- `StreamTx(tx)`: En strømsender for serveren som innpakker `FrameTx`, og tilbyr `send(item)`, `send_raw(payload)` og `is_closed()`
- `StatusError`: En statusunntak som ekstraktoren eller hjelpelogikken kaster, og som inneholder `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` og `message()`
