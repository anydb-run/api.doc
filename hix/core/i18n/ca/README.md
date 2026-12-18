# hix/core

Runtime central del RPC del servidor de `hix`, encarregat de decodificar les sol·licituds en lots, programar en paral·lel les subtrucades i escriure en flux els marcs de resposta segons l'ordre de finalització.

Coordina l'escriptura de `Set-Cookie` i dels capsers de resposta mitjançant una barrera d'escriptura; reutilitza, gràcies a l'embornal del context del lot, els resultats d'extracció asíncrona (identitat, codis de verificació, etc.) dins del mateix lot, i cancel·la automàticament les tasques pendents quan el client es desconnecta o s'esgota el temps d'espera.

La definició del protocol de comunicació en producció es troba a [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), i la base del servei HTTP a [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Exemple d'ús

Importeu-lo a `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Implementeu `RpcHandler` i munteu-lo com a servei HTTP:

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
      // Les múltiples trucades dins del mateix lot comparteixen el resultat del mateix extractor
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Després de declarar writes_head, es poden escriure de manera segura els capsers de resposta i les cookies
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

// Muntar al rutejador i configurar els paràmetres de processament per lots
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Documentació de les interfícies

### Programació i configuració del servei

- `RpcHandler`: trait de distribució dels punts finals del servidor, que inclou `func_meta(func_id)` i la trucada asíncrona `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: metadades estàtiques de programació de funcions, amb els camps `is_stream`, `writes_head` i `name`; es pot construir el valor per defecte amb `FuncMeta::default()`
- `RpcConfig`: configuració dels límits de lots i dels temps d'espera, que inclou `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` i `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: calcula el límit màxim de bytes del cos de la sol·licitud, incloent-hi la sobrecàrrega de les metadades
- `RpcService(handler, cfg?)`: envolta `RpcHandler` com a `@srv.Service`, rep sol·licituds en lots mitjançant `PUT` i retorna els marcs en flux
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: temps d'espera per defecte, en mil·lisegons, de la barrera d'escriptura dels capsers de resposta

### Context del lot i extractors

- `Ctx(req, extra_li?, resp_headers?)`: context d'execució compartit per una sol·licitud HTTP en lot
- `Ctx::extract(key, loader)`: executa `loader` una sola vegada dins del mateix lot segons la clau tipificada `ExtKey[T]` i emmagatzema en memòria cau el resultat o l'error
- `ExtKey()`: assigna una clau de tipus d'extractor de lot globalment única
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: llegeixen els capsers de la sol·licitud subjacent, el domini, la IP del client després de la resolució, els atributs de la sol·licitud i les variables d'entorn
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: llegeixen, segons el byte de tipus, la càrrega útil d'extensió del lot o la resposta del codi de verificació
- `Ctx::resp_headers()`: obté el conjunt de capsers de resposta que s'enviaran un cop s'alliberi la barrera d'escriptura
- `ClientIp` / `extract_client_ip(ctx)`: extreu la IP del client resoluda mitjançant `@mw.RealIp` o l'adreça del par; `to_string()` la converteix en cadena
- `SetHeader(ctx)`: ofereix `set(name, value)` i `append(name, value)` per escriure capsers de resposta
- `SetCookie(ctx)`: ofereix `set(attr)`, `set_max(name, value, domain?)` i `del(name, domain?)` per escriure `Set-Cookie`

### Marcs de resposta i enviament en flux

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: envien un marc d'estat d'èxit i el valor de retorn codificat amb `icode`
- `FrameTx::send_err(err)`: envia un marc d'error de negoci i el valor d'error codificat amb `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: envia un marc de protocol amb l'estat especificat i allibera automàticament la barrera d'escriptura
- `FrameTx::release_head()` / `FrameTx::is_closed()`: allibera manualment la barrera d'escriptura o comprova si el client ja s'ha desconnectat
- `StreamTx(tx)`: envoltador d'enviament en flux per al servidor que envolta `FrameTx` i ofereix `send(item)`, `send_raw(payload)` i `is_closed()`
- `StatusError`: excepció d'estat llançada per un extractor o per lògica auxiliar, que inclou `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` i `message()`
