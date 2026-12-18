# hix/core

Runtime core RPC del lato server di `hix`, responsabile della decodifica delle richieste batch, della pianificazione concorrente delle sottovocazioni e della scrittura in flusso dei frame di risposta nell'ordine di completamento.

Coordina la scrittura di `Set-Cookie` e degli header di risposta tramite una barriera di scrittura; riutilizza, tramite la cache del contesto batch, i risultati di estrazione asincrona (identità, token di verifica, ecc.) all'interno dello stesso batch e annulla automaticamente le attività non completate in caso di disconnessione del client o timeout.

Per la definizione del protocollo di comunicazione in produzione, vedere [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire); per la base del servizio HTTP, vedere [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Esempio d'uso

Importare in `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Implementare `RpcHandler` e montarlo come servizio HTTP:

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
      // Le chiamate multiple all'interno dello stesso batch condividono lo stesso risultato dell'estrattore
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Dopo aver dichiarato writes_head, è possibile scrivere in sicurezza gli header di risposta e i cookie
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

// Montare sul router e configurare i parametri di elaborazione batch
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Descrizione delle interfacce

### Pianificazione e configurazione del servizio

- `RpcHandler`: caratteristica di distribuzione degli endpoint lato server, che include `func_meta(func_id)` e la chiamata asincrona `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: metadati statici per la pianificazione delle funzioni, con i campi `is_stream`, `writes_head` e `name`; è possibile costruire i valori predefiniti con `FuncMeta::default()`
- `RpcConfig`: configurazione dei limiti batch e dei timeout, che include `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` e `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: calcola il limite massimo in byte del corpo della richiesta, includendo l'overhead dei metadati
- `RpcService(handler, cfg?)`: incapsula `RpcHandler` in un `@srv.Service`, accetta richieste batch `PUT` e restituisce i frame in flusso
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: timeout predefinito in millisecondi per l'attesa della barriera di scrittura degli header di risposta

### Contesto batch ed estrattori

- `Ctx(req, extra_li?, resp_headers?)`: contesto di esecuzione condiviso per una singola richiesta batch HTTP
- `Ctx::extract(key, loader)`: per la chiave tipizzata `ExtKey[T]`, esegue `loader` una sola volta all'interno dello stesso batch e ne memorizza nel cache il risultato o l'errore
- `ExtKey()`: assegna una chiave di tipo globalmente univoca per gli estrattori batch
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: leggono gli header della richiesta sottostante, il dominio, l'IP del client risolto, gli attributi della richiesta e le variabili d'ambiente
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: leggono il payload esteso del batch o la risposta al captcha in base al tipo di byte
- `Ctx::resp_headers()`: ottiene l'insieme degli header di risposta che verranno inviati dopo il rilascio della barriera di scrittura
- `ClientIp` / `extract_client_ip(ctx)`: estrae l'IP del client tramite `@mw.RealIp` o la risoluzione dell'indirizzo peer; `to_string()` lo converte in stringa
- `SetHeader(ctx)`: fornisce `set(name, value)` e `append(name, value)` per scrivere gli header di risposta
- `SetCookie(ctx)`: fornisce `set(attr)`, `set_max(name, value, domain?)` e `del(name, domain?)` per scrivere `Set-Cookie`

### Frame di risposta e invio in flusso

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: invia un frame di stato di successo e il valore di ritorno codificato in `icode`
- `FrameTx::send_err(err)`: invia un frame di errore applicativo e il valore di errore codificato in `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: invia un frame di stato del protocollo specificato e rilascia automaticamente la barriera di scrittura
- `FrameTx::release_head()` / `FrameTx::is_closed()`: rilascia manualmente la barriera di scrittura o rileva se il client si è già disconnesso
- `StreamTx(tx)`: incapsula `FrameTx` come inviatore in flusso lato server, fornendo `send(item)`, `send_raw(payload)` e `is_closed()`
- `StatusError`: eccezione di stato lanciata dall'estrattore o dalla logica ausiliaria, che include `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` e `message()`
