# pg

Cliente asíncrono de PostgreSQL implementado íntegramente en MoonBit, basado en tuberías compartidas y en la capa de transporte, con soporte para los objetivos Wasm-GC de Native y Cloudflare Workers `cloudflare:sockets`

Admite autenticación SCRAM-SHA-256 / MD5 / en texto plano, TLS directo y actualización mediante StartTLS, solicitudes concurrentes por tubería, transacciones exclusivas con reversión automática mediante `with_tx`, caché de sentencias precompiladas de capacidad fija basada en `@lru.Lru`, consolidación en un único viaje de ida y vuelta de los fallos de caché de sentencias precompiladas, canal asíncrono de notificaciones `LISTEN` / `NOTIFY`, pool de conexiones acotado (`Pool`), así como conmutación por fallo y establecimiento concurrente de conexiones entre múltiples pares (`PeerClient` y `ReadOnly`)

## Ejemplos de uso

Importar en `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Conectarse a una instancia PostgreSQL mediante una cadena de conexión y ejecutar consultas y transacciones concurrentes:

```moonbit
// Construir la configuración a partir de una URI y gestionar automáticamente el cierre mediante with_client
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Reutilización concurrente de tuberías y aciertos en la caché de sentencias precompiladas dentro de la misma conexión
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Transacción exclusiva: si la función lanza un error o se produce una cancelación asíncrona, enviar ROLLBACK mediante protect_from_cancel
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Habilitar enrutamiento de alta disponibilidad y reintentos de solo lectura para múltiples nodos PostgreSQL:

```moonbit
// Analizar cadenas de conexión con múltiples nodos separados por comas y establecer conexiones
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() encapsula la interfaz Executor; al interrumpirse la transmisión, realiza conmutación ante fallos y reintentos seguros
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Las consultas de escritura no se reenvían silenciosamente tras una desconexión
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Diseño de optimización de rendimiento

- Compartir [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` de fusión por microlotes full-duplex (`auto_pipeline` está habilitado por defecto y se puede ajustar o desactivar mediante `auto_pipeline` y `auto_pipeline_limit`): las solicitudes concurrentes en la misma conexión se agrupan en microlotes de escritura y se envían; las respuestas se reordenan según su secuencia en las corutinas de lectura Leader-Follower
- Cancelación de consultas fuera de banda y observabilidad: `Client` registra `BackendKeyData` durante la fase de negociación; mediante `cancel_query()` se puede enviar un `CancelRequest` para interrumpir consultas lentas en el servidor. Admite la cancelación programada con `cancel_on_timeout` y el registro del tiempo de ejecución de SQL mediante el gancho `on_query`
- Importación y exportación por flujo con `COPY`: mediante un canal exclusivo y sincrónico, admite la escritura por lotes con `copy_in` y la salida por callback por fotograma con `copy_out`; se combina con el pool de conexiones acotado `Pool` para aislar transacciones concurrentes
- `@lru.Lru` para la caché de sentencias precompiladas, la decodificación de columnas de resultados binarios y la deduplicación en un solo viaje: las sentencias SQL de la misma estructura se almacenan en caché por fragmentos según el OID de los parámetros; al crear una tabla por primera vez y añadirla a la caché, se precalcula `result_formats` según `@pg_proto.supports_binary_result`. En caso de acierto en caché, se solicita el formato binario para las columnas con decodificación binaria nativa, mientras que para `type_map` personalizados o columnas de fecha y hora se conserva el formato de texto. En arranques en frío concurrentes con la misma SQL, `@rt.Waiter` consolida las solicitudes de precompilación; al expulsar de la caché, los mensajes `Close(S)` se fusionan en un solo viaje de ida y vuelta para la nueva sentencia
- Protección del estado de transacción: impide el envío de `BEGIN`, `COMMIT` o `ROLLBACK` sin estar dentro de `with_tx`; si se produce una excepción dentro de `with_tx` o una cancelación externa mediante `@rt.race`, se envía un `ROLLBACK` en la sección no cancelable

## Descripción de la interfaz

### Configuración y cliente mononodo

- `Config::from_url(url)`: análisis de cadenas de conexión `postgres://` / `postgresql://`; admite `sslmode` (`prefer` / `allow` establece `tls_optional` y devuelve a texto plano si el servidor rechaza TLS; `require` / `verify-*` exige TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` y `auto_pipeline`; `Config` también admite `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` y la configuración de `dialer`
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: Estructura de notificaciones asíncronas que incluye `pid`, `channel` y `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: Pool de conexiones asíncronas acotado basado en semáforos, compatible con `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` e implementa `Executor`
- `Executor`, `Tx`, `QueryResult`, `Row`: la implementación de `Executor` solo debe proporcionar `query` y `simple_query`; `query_one` y `exec` ofrecen una implementación predeterminada basada en `query`

### Clientes pares de alta disponibilidad y tipos de error

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: reutiliza la plantilla de configuración de un solo nodo mediante `node : Config` y, combinada con el conjunto de nodos pares y los parámetros de retroceso y contramedida, es gestionada por [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: implementa `Executor` para el enrutamiento de solo lectura y proporciona `query_scalar`, lo que permite a la lógica del repositorio cambiar a nodos esclavos pares o a la misma instancia primaria
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; ofrece los métodos `is_transport()` y `message()`

La codificación y decodificación del protocolo subyacente se describe en [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Pruebas locales en contenedores

El directorio incluye un entorno de prueba de PostgreSQL SCRAM-SHA-256 con dos nodos; véase [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Establezca `ANYDB_LIVE_DOCKER=1` y ejecute `moon test --target native pg` para llevar a cabo pruebas de integración de extremo a extremo con bases de datos reales.
