# conn

Motor de conexión subyacente compartido entre PostgreSQL y Valkey, que ofrece un pipeline Leader-Follower de microagregación dúplex completa, un pool de caché de conexión por activación individual por clave y un pool de conexiones acotado con semáforos.

Concentra en un mismo paquete la lectura y escritura dúplex completa de sockets, la agregación asíncrona de escrituras, el vaciado por lotes mediante `@rt.pause()`, la decodificación y distribución de respuestas Leader-Follower, el omiso de cancelaciones concurrentes y el control exclusivo de transacciones, de modo que los clientes de protocolo de nivel superior se centren en el análisis de tramas y en la capa semántica. El búfer de lectura por flujo deslizante de bajo nivel, `ReadBuf`, se encuentra en [buf](https://github.com/anydb-run/api/tree/main/buf).

## Ejemplos de uso

Importar en `moon.pkg`:

```moonbit
import {
  "anydb/api/conn",
}
```

Construir un pipeline dúplex completo genérico a partir de la capa de transporte y un adaptador de codificación/decodificación de protocolos, y reutilizar las conexiones en el pool según la dirección del nodo:

```moonbit
// Adaptar los flujos de tramas de solicitud y respuesta mediante Codec
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Ejecución concurrente dúplex completa; el sistema agrega automáticamente en micro lotes las escrituras de solicitudes adyacentes
let reply = pipe.execute(wire_bytes, req)

// Almacenar en caché las conexiones por dirección; la primera conexión concurrente se fusiona automáticamente mediante activación individual
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Diseño y rendimiento

- Agregación de micro lotes en escritura: tras entrar en la sección crítica de escritura, se almacenan en caché las tramas pendientes y se cede el fragmento de programación de la microtarea actual mediante `@rt.pause()`. De este modo, los mensajes enviados por las corutinas concurrentes de la misma ronda se combinan en una única escritura, cuyo límite está regulado por `WRITE_COALESCE_LIMIT`, lo que reduce las llamadas al sistema y los viajes de ida y vuelta con el tiempo de ejecución de borde
- Convergencia de lectura Leader-Follower: en cada instante solo una corutina líder lee el flujo de transporte y entrega los datos, por orden, a la primera solicitud de la cola u omite las solicitudes ya canceladas. Antes de finalizar o salir, despierta al siguiente esperante, evitando la contención entre lectores y el desajuste del pipeline
- Control exclusivo de transacciones: `with_exclusive` bloquea las solicitudes concurrentes normales posteriores hasta que la transacción o la operación por lotes converja, impidiendo que otras corutinas introduzcan escrituras en el flujo de la transacción

## Descripción de las interfaces

### Adaptadores de protocolo y pipeline dúplex completo

- `Codec[Req, Resp]` y `StepResult[Resp]`: desacoplan la entrada binaria fragmentada y la determinación de finalización de la solicitud mediante `feed`, `step` y `on_fatal`. `StepResult` incluye `NeedMore`, `Done(Resp)` y `Failed(Error)`
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: crea un pipeline de conexión dúplex completo
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: envía un fragmento de bytes o escribe directamente en el `@buf.ByteBuf` compartido y espera la respuesta
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: control exclusivo de transacciones, extracción y envío de tramas paso a paso, y espera a que la cola de escritura quede vacía
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: consulta del estado del pipeline y recuperación ante fallos

### Pool de conexiones y clasificación de errores

- `Pool(is_closed~, close_conn~, closed_error~)`: pool de conexiones que reutiliza mediante activación individual por clave. Proporciona `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()` y `length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: pool de conexiones acotado basado en semáforos con préstamo y devolución, que admite comprobaciones de salud al devolver conexiones y ofrece `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()` y `close()`
- `classify_error(err)` y `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): clasifican los errores subyacentes en categorías de error unificadas

El código fuente y las pruebas se encuentran en [conn](https://github.com/anydb-run/api/tree/main/conn).
