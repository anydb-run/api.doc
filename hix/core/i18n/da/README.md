# hix/core

`hix` serverens RPC-kernel-runtime, som håndterer afkodning af batchforespørgsler, samtidig planlægning af underkald og strømvis tilbagelevering af svarrammer i færdigstillelsesorden.

Koordinerer skrivning af `Set-Cookie` og svarhoveder via en spærre for svarhoveder, genbruger asynkront udtrukne resultater som identitet og bekræftelseskoder inden for samme batch via en batchkontekstcache, og annullerer automatisk ufuldførte opgaver, når klienten afbryder forbindelsen eller der opstår timeout.

Definitionen af kommunikationsprotokollen i produktion findes i [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), og HTTP-tjenestens grundlag findes i [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Brugseksempel

Importér i `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Implementér `RpcHandler` og monter den som en HTTP-tjeneste:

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
      // Flere kald inden for samme batch deler resultater fra samme udtrækningsobjekt
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Efter deklaration af writes_head kan svarhoveder og cookies skrives sikkert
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

// Monter på routeren og konfigurer batchparametre
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Interfacebeskrivelse

### Tjenesteplanlægning og -konfiguration

- `RpcHandler`: Kendetegn for distribution af serverpunkter, herunder `func_meta(func_id)` og det asynkrone `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: Statisk planlægningsmetadata for funktioner med felterne `is_stream`, `writes_head` og `name`. Standardværdier kan oprettes med `FuncMeta::default()`
- `RpcConfig`: Konfiguration af batchbegrænsninger og timeouts, herunder `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` og `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: Beregner den øvre grænse for anmodningens krop i bytes, inklusive metadata-overhead
- `RpcService(handler, cfg?)`: Indhyller `RpcHandler` som en `@srv.Service`, modtager `PUT`-batchforespørgsler og returnerer rammer strømvis
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: Standardtimeout i millisekunder for ventetid ved spærren for svarhoveder

### Batchkontekst og udtrækningsobjekter

- `Ctx(req, extra_li?, resp_headers?)`: En kørekontekst, der deles af alle kald i en enkelt HTTP-batchforespørgsel
- `Ctx::extract(key, loader)`: Udfører `loader` kun én gang inden for samme batch efter den typede nøgle `ExtKey[T]` og cachere resultatet eller fejlen
- `ExtKey()`: Allokere en globalt unik nøgle til en udtrækningsobjekttype i batchen
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: Læs den underliggende anmodning, hoveder, vært, den opslåede klient-IP, anmodningsegenskaber og miljøvariabler
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: Læs batchekstra data eller besvarelse af en captcha efter typebyte
- `Ctx::resp_headers()`: Hent den samling af svarhoveder, der sendes efter spærren for svarhoveder er frigivet
- `ClientIp` / `extract_client_ip(ctx)`: Udtræk klient-IP'en efter behandling med `@mw.RealIp` eller opslag af modpartens adresse; konvertér til en streng med `to_string()`
- `SetHeader(ctx)`: Tilbyd `set(name, value)` og `append(name, value)` til at skrive til svarhoveder
- `SetCookie(ctx)`: Tilbyd `set(attr)`, `set_max(name, value, domain?)` og `del(name, domain?)` til at skrive `Set-Cookie`

### Svarrammer og strømvis afsendelse

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: Send en ramme med successtatus og en returværdi kodet med `icode`
- `FrameTx::send_err(err)`: Send en ramme med forretningsfejl og en fejlkode kodet med `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: Send en ramme med den angivne protokollstatus og frigiv automatisk spærren for svarhoveder
- `FrameTx::release_head()` / `FrameTx::is_closed()`: Frigiv manuelt spærren for svarhoveder eller kontroller, om klienten allerede har afbrudt forbindelsen
- `StreamTx(tx)`: Indhyller `FrameTx` som en strømvis afsender på serversiden og tilbyder `send(item)`, `send_raw(payload)` og `is_closed()`
- `StatusError`: En statusundtagelse, der kastes af udtrækningsobjekter eller understøttende logik, herunder `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` og `message()`
