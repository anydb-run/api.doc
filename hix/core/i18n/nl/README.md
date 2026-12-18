# hix/core

De `hix` server-RPC-kernkernel is verantwoordelijk voor het decoderen van batchverzoeken, het gelijktijdig plannen van subaanroepen en het in voltooingsvolgorde streamen van responsframes terug.

Via een schrijbbarrère in de responskoppen wordt `Set-Cookie` gecoördineerd met het schrijven van responskoppen; via een batchcontext-cache worden asynchrone extractieresultaten zoals identiteit en verificatiecodes binnen dezelfde batch hergebruikt; onvoltooide taken worden automatisch geannuleerd bij een clientverbreek of time-out.

Zie [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) voor de definitie van het online communicatieprotocol en [http/srv](https://github.com/anydb-run/api/tree/main/http/srv) voor de HTTP-servicebasis.

## Gebruiksvoorbeeld

Importeer in `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Implementeer `RpcHandler` en koppel dit aan als HTTP-service:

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
      // Meerdere aanroepen binnen dezelfde batch delen hetzelfde extractieresultaat
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Na declaratie van writes_head kunnen responskoppen en cookies veilig worden geschreven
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

// Koppel aan de router en configureer de batchparameters
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Interfacebeschrijving

### Serviceplanning en -configuratie

- `RpcHandler`: kenmerk voor server-eindpuntsdistributie, bevat `func_meta(func_id)` en de asynchrone `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: statische planningsmetadata voor een functie, met de velden `is_stream`, `writes_head` en `name`; gebruik `FuncMeta::default()` om een standaardwaarde te construeren
- `RpcConfig`: configuratie voor batchlimieten en time-outs, bevat `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` en `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: berekent de maximale bytes voor de requestbody, inclusief metadata-overhead
- `RpcService(handler, cfg?)`: verpakt `RpcHandler` als `@srv.Service`, ontvangt `PUT`-batchverzoeken en geeft frames gestreamd terug
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: de standaard time-out in milliseconden voor de schrijbbarrère van responskoppen

### Batchcontext en extractoren

- `Ctx(req, extra_li?, resp_headers?)`: de gedeelde uitvoeringscontext voor een enkel HTTP-batchverzoek
- `Ctx::extract(key, loader)`: voert voor een getypeerde sleutel `ExtKey[T]` binnen dezelfde batch slechts één keer `loader` uit en cacheert het resultaat of de fout
- `ExtKey()`: wijst een wereldwijd unieke type-sleutel toe voor een batchextractor
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: leest de onderliggende requestkoppen, de domeinnaam, het geanalyseerde client-IP-adres, de requestattributen en omgevingsvariabelen
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: leest op basis van het typebyte batch-uitbreidingspayloads of antwoorden op verificatiecodes
- `Ctx::resp_headers()`: haalt de verzameling responskoppen op die na vrijgave van de schrijbbarrère worden verzonden
- `ClientIp` / `extract_client_ip(ctx)`: extraheert het via `@mw.RealIp` of het tegenpartijadres geanalyseerde client-IP-adres; `to_string()` zet dit om naar een string
- `SetHeader(ctx)`: biedt `set(name, value)` en `append(name, value)` om responskoppen te schrijven
- `SetCookie(ctx)`: biedt `set(attr)`, `set_max(name, value, domain?)` en `del(name, domain?)` om `Set-Cookie` te schrijven

### Responsframes en gestreamde verzending

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: verzendt een successtatusframe en een met `icode` gecodeerde retourwaarde
- `FrameTx::send_err(err)`: verzendt een business-foutframe en een met `icode` gecodeerde foutwaarde
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: verzendt een protocolstatusframe met een opgegeven status en geeft de schrijbbarrère automatisch vrij
- `FrameTx::release_head()` / `FrameTx::is_closed()`: geeft de schrijbbarrère handmatig vrij of detecteert of de client is verbroken
- `StreamTx(tx)`: een serverkant-gestreamde verzender die `FrameTx` verpakt, biedt `send(item)`, `send_raw(payload)` en `is_closed()`
- `StatusError`: een statusuitzondering die wordt gegenereerd door een extractor of hulplogica, bevat `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` en `message()`
