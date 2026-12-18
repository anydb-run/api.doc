# hix/core

Runtime central RPC do servidor de `hix`, encargado de decodificar solicitudes por lotes, programar concurrentemente subchamadas e escribir de volta en fluxo os fotogramas de resposta na orde de finalización.

Coordina a escritura de `Set-Cookie` e dos cabeceiros de resposta mediante unha barreira de escritura de cabeceiros; reutiliza a través da caché do contexto por lotes os resultados de extracción asíncrona de identidade, códigos de verificación e outros datos dentro do mesmo lote; e cancela automaticamente as tarefas non rematadas cando o cliente se desconecta ou se produce un tempo de espera esgotado.

As definicións do protocolo de comunicación en produción atópanse en [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), e a base do servizo HTTP, en [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Exemplos de uso

Importar en `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Implementar `RpcHandler` e montalo como servizo HTTP:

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
      // Múltiples chamadas dentro do mesmo lote comparten o resultado do mesmo extractor
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Tras declarar writes_head, pódense escribir de forma segura os cabeceiros de resposta e as cookies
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

// Montar no enrutador e configurar os parámetros de procesamento por lotes
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Descrición das interfaces

### Programación e configuración do servizo

- `RpcHandler`: característica de distribución dos puntos finais do servidor, que inclúe `func_meta(func_id)` e a chamada asíncrona `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: metadados estáticos de programación de funcións, cos campos `is_stream`, `writes_head` e `name`; pódense crear valores predeterminados con `FuncMeta::default()`
- `RpcConfig`: configuración dos límites por lotes e dos tempos de espera, que inclúe `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` e `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: calcula o límite superior en bytes do corpo da solicitude, incluíndo a sobrecarga dos metadados
- `RpcService(handler, cfg?)`: envolve `RpcHandler` nun `@srv.Service`, recibe solicitudes por lotes `PUT` e retorna os fotogramas en fluxo
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: tempo de espera predeterminado en milisegundos da barreira de escritura dos cabeceiros de resposta

### Contexto por lotes e extractores

- `Ctx(req, extra_li?, resp_headers?)`: contexto de execución compartido por unha única solicitude HTTP por lotes
- `Ctx::extract(key, loader)`: executa `loader` unha única vez dentro do mesmo lote segundo a clave tipada `ExtKey[T]` e almacena en caché o resultado ou o erro
- `ExtKey()`: asigna unha clave globalmente única para o tipo de extractor por lotes
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: len os cabeceiros subxacentes da solicitude, o dominio, a IP do cliente resolta, os atributos da solicitude e as variables de contorno
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: len segundo o tipo de byte a carga útil de extensión do lote ou a resposta do código de verificación
- `Ctx::resp_headers()`: obtén o conxunto de cabeceiros de resposta que se enviarán tras liberar a barreira de escritura
- `ClientIp` / `extract_client_ip(ctx)`: extrae a IP do cliente obtida mediante `@mw.RealIp` ou mediante a resolución da enderezo do par; `to_string()` convértea nunha cadea
- `SetHeader(ctx)`: ofrece `set(name, value)` e `append(name, value)` para escribir cabeceiros de resposta
- `SetCookie(ctx)`: ofrece `set(attr)`, `set_max(name, value, domain?)` e `del(name, domain?)` para escribir `Set-Cookie`

### Fotogramas de resposta e envío en fluxo

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: envía un fotograma de estado correcto e o valor de retorno codificado con `icode`
- `FrameTx::send_err(err)`: envía un fotograma de erro de negocio e o valor de erro codificado con `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: envía un fotograma de estado do protocolo especificado e libera automaticamente a barreira de escritura
- `FrameTx::release_head()` / `FrameTx::is_closed()`: libera manualmente a barreira de escritura ou comproba se o cliente xa se desconectou
- `StreamTx(tx)`: emisor en fluxo do lado do servidor que envolve `FrameTx`, que ofrece `send(item)`, `send_raw(payload)` e `is_closed()`
- `StatusError`: excepción de estado lanzada polos extractores ou pola lóxica auxiliar, que inclúe `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` e `message()`
