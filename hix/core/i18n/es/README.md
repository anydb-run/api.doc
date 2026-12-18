# hix/core

`hix` es el tiempo de ejecución central del RPC del lado del servidor, encargado de decodificar solicitudes por lotes, programar llamadas subsidiarias de forma concurrente y reescribir los marcos de respuesta en secuencia según el orden de finalización.

Coordina la escritura de `Set-Cookie` y los encabezados de respuesta mediante una barrera de escritura de encabezados; reutiliza mediante caché de contexto por lote los resultados de extracción asíncrona (identidad, captcha, etc.) dentro del mismo lote y cancela automáticamente las tareas pendientes ante desconexión del cliente o tiempo de espera.

La definición del protocolo de comunicación en producción se encuentra en [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire); la base del servicio HTTP, en [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Ejemplo de uso

Importar en `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Implementar `RpcHandler` y montarlo como servicio HTTP:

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
      // Múltiples llamadas dentro del mismo lote comparten el resultado del mismo extractor
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Tras declarar writes_head, se pueden escribir de forma segura los encabezados de respuesta y las cookies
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

// Montar en el enrutador y configurar los parámetros de procesamiento por lotes
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Descripción de la interfaz

### Programación y configuración del servicio

- `RpcHandler`: característica de distribución de puntos finales del servidor, que incluye `func_meta(func_id)` y la llamada asíncrona `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: metadatos estáticos de programación de funciones, con los campos `is_stream`, `writes_head` y `name`; se pueden construir valores predeterminados mediante `FuncMeta::default()`
- `RpcConfig`: configuración de límites por lote y tiempos de espera, que incluye `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` y `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: calcula el límite máximo de bytes del cuerpo de la solicitud, incluyendo la sobrecarga de metadatos
- `RpcService(handler, cfg?)`: envuelve `RpcHandler` como `@srv.Service`, recibe solicitudes por lotes mediante `PUT` y devuelve los marcos de forma secuencial
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: tiempo de espera predeterminado en milisegundos para la barrera de escritura de encabezados de respuesta

### Contexto por lote y extractores

- `Ctx(req, extra_li?, resp_headers?)`: contexto de ejecución compartido para una única solicitud HTTP por lotes
- `Ctx::extract(key, loader)`: ejecuta `loader` una sola vez dentro del mismo lote según la clave tipada `ExtKey[T]` y almacena en caché el resultado o el error
- `ExtKey()`: asigna una clave de tipo global y única para extractores por lote
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: leen los encabezados subyacentes, el dominio, la IP del cliente resuelta, los atributos de la solicitud y las variables de entorno
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: leen la carga útil de extensión por lote o la respuesta del captcha según el tipo de byte
- `Ctx::resp_headers()`: obtiene el conjunto de encabezados de respuesta que se emitirán tras liberar la barrera de escritura
- `ClientIp` / `extract_client_ip(ctx)`: extrae la IP del cliente resuelta mediante `@mw.RealIp` o la dirección del par; `to_string()` la convierte en cadena
- `SetHeader(ctx)`: proporciona `set(name, value)` y `append(name, value)` para escribir encabezados de respuesta
- `SetCookie(ctx)`: proporciona `set(attr)`, `set_max(name, value, domain?)` y `del(name, domain?)` para escribir `Set-Cookie`

### Marcos de respuesta y envío secuencial

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: envían un marco de estado de éxito y el valor de retorno codificado en `icode`
- `FrameTx::send_err(err)`: envía un marco de error de negocio y el valor de error codificado en `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: envían un marco de estado del protocolo especificado y liberan automáticamente la barrera de escritura
- `FrameTx::release_head()` / `FrameTx::is_closed()`: liberan manualmente la barrera de escritura o comprueban si el cliente ya se ha desconectado
- `StreamTx(tx)`: envolvedor de envío secuencial del lado del servidor para `FrameTx`, que proporciona `send(item)`, `send_raw(payload)` e `is_closed()`
- `StatusError`: excepción de estado lanzada por extractores o lógica auxiliar, que incluye `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` y `message()`
