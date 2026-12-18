# hix/core

Die `hix` seversy-RPC-kernuitvoeringstydperk, verantwoordelik vir die ontkodeer van batchversoeke, gelyktydige beplanning van subaanroepe en die stroomsgewyse terugskryf van responsrame in voltooiingsvolgorde.

Koordineer die skryf van `Set-Cookie` en responskoppe deur middel van 'n responskop-skryfbarrière, hergebruik resultate van asinchrone onttrekkings soos identiteit en verifikasiekodes binne dieselfde batch deur 'n batchkonteksgeheue, en kanselleer outomaties onvoltooide take wanneer die kliënt die verbinding verbreek of 'n tydperk oorskry.

Die aanlyn-kommunikasieprotokol is gedefinieer in [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire); die HTTP-diensbasis is te vind in [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Gebruiksvoorbeeld

Voer in `moon.pkg` in:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Implementeer `RpcHandler` en koppel dit as 'n HTTP-diens:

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
      // Herhaalde aanroepe binne dieselfde batch deel dieselfde onttrekkingsresultaat
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Nadat writes_head verklaar is, kan responskoppe en koekies veilig geskryf word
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

// Koppel dit aan die roeteerder en konfigureer die batchverwerkingsparameters
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Koppelvlak-opsomming

### Diensbeplanning en -konfigurasie

- `RpcHandler`: Seversy-puntverspreidingskenmerk, bevat `func_meta(func_id)` en die asinchrone `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: Statiese beplanningsmetadata vir funksies, met velds `is_stream`, `writes_head` en `name`; 'n standaardwaarde kan met `FuncMeta::default()` geskep word
- `RpcConfig`: Konfigurasie vir batchbeperkings en tydperke, bevat `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` en `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: Bereken die maksimum aantal grepe vir die versoekliggaam, insluitend metadata-oorhead
- `RpcService(handler, cfg?)`: Verpak `RpcHandler` as `@srv.Service`, aanvaar `PUT`-batchversoeke en stuur responsrame
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`：Die verstekwagtydperk in millisekondes vir die skryf-responskop-barrière

### Batchkonteks en -ekstrakteerder

- `Ctx(req, extra_li?, resp_headers?)`：Die gedeelde uitvoeringskonteks vir ’n enkele HTTP-batchversoek
- `Ctx::extract(key, loader)`：Voer `loader` een keer uit volgens die getipeerde sleutel `ExtKey[T]` binne dieselfde batch en kas die resultaat of fout
- `ExtKey()`：Ken ’n wêreldwyd unieke sleutel vir die batch-ekstrakteerder se tipe toe
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`：Lees die onderliggende versoekoppe, domeinnaam, ontbinde kliënt-IP, versoek-attributes en omgewingsvariabele
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`：Lees die batch-uitbreidingslading of kaptiempoantwoord volgens die tipe-baai
- `Ctx::resp_headers()`：Verkry die versameling responskoppe wat ná die vrystelling van die skryfbarrière gestuur word
- `ClientIp` / `extract_client_ip(ctx)`：Extraheer die kliënt-IP wat deur `@mw.RealIp` of die teenoorgestelde adres ontbind is; `to_string()` skakel dit na ’n string om
- `SetHeader(ctx)`：Verskaf `set(name, value)` en `append(name, value)` om responskoppe te skryf
- `SetCookie(ctx)`：Verskaf `set(attr)`, `set_max(name, value, domain?)` en `del(name, domain?)` om `Set-Cookie` te skryf

### Responsrame en gestroomde versending

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`：Stuur ’n suksesstatusraam en die `icode`-gekodeerde terugwaarde
- `FrameTx::send_err(err)`：Stuur ’n sakefoutraam en die `icode`-gekodeerde foutwaarde
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`：Stuur ’n raam met die gespesifiseerde protokolstatus en stel die skryfbarrière outomaties vry
- `FrameTx::release_head()` / `FrameTx::is_closed()`：Stel die skryfbarrière handmatig vry of bepaal of die kliënt reeds ontkoppel is
- `StreamTx(tx)`：’n Bedienergestroomde versender wat `FrameTx` omhul en `send(item)`, `send_raw(payload)` en `is_closed()` verskaf
- `StatusError`：’n Statusuitsondering wat deur die ekstrakteerder of hulplogika gewerp word; bevat `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` en `message()`
