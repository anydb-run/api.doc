# pg

Cliente asíncrono de PostgreSQL implementado integramente en MoonBit, baseado en canles compartidas no nivel de transporte, con soporte para obxectivos Native e Wasm-GC `cloudflare:sockets` de Cloudflare Workers.

Autenticación SCRAM-SHA-256 / MD5 / texto plano, actualización mediante TLS directo e StartTLS, solicitudes concurrentes por canle, transaccións exclusivas con reversión automática mediante `with_tx`, caché de sentenzas precompiladas de capacidade fixa baseada en `@lru.Lru`, consolidación nunha única ida e volta das sentenzas precompiladas non presentes na caché, canles asíncronas de notificación mediante `LISTEN` / `NOTIFY`, conxunto de conexións limitado (`Pool`), así como failover entre múltiples pares e establecemento paralelo de conexións (`PeerClient` e `ReadOnly`).

## Exemplos de uso

Importar en `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Conectar a un PostgreSQL independente mediante unha cadea de conexión e executar consultas e transaccións concurrentes:

```moonbit
// Construír a configuración a partir dunha URI e xestionar automaticamente o peche mediante with_client
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Reutilización concurrente da canle e aproveitamento da caché de precompilación na mesma conexión
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Transacción exclusiva: cando a función lanza un erro ou se atopa cunha cancelación asíncrona, envía ROLLBACK mediante protect_from_cancel
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Activación do enrutamento de alta dispoñibilidade e do reintento de só lectura cara a múltiples nodos PostgreSQL en modo par:

```moonbit
// Admite a análise de cadeas de conexión con varios nodos separados por comas e a creación de conexións de reserva
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() encapsula a interface Executor; cando se interrompe a transmisión, realiza unha conmutación por fallo e reintenta de forma segura
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // As consultas de escritura non se reexecutan en silencio tras unha perda de conexión
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Deseño de optimización do rendemento

- Compartición do `Pipeline` dúplex de microlotes de [conn](https://github.com/anydb-run/api/tree/main/conn) (`auto_pipeline` está activado por defecto e pódese axustar ou desactivar mediante `auto_pipeline` e `auto_pipeline_limit`): as solicitudes concurrentes na mesma conexión agrúpanse en microlotes de escritura programados; as respostas reprodúcense en orde de liña nas corrutinas de lectura Leader-Follower
- Cancelación de consultas fóra de banda e observabilidade: durante a fase de maneno de mans, `Client` rexistra `BackendKeyData`; pódese enviar `CancelRequest` mediante `cancel_query()` para interromper consultas lentas no servidor; admite a cancelación programada con `cancel_on_timeout` e o enganche `on_query` para rexistrar a duración do SQL
- Importación e exportación por fluxo con `COPY`: mediante un canle exclusivo e sincronizado, admite a escritura por lotes con `copy_in` e a saída por devolución de chamada fotograma a fotograma con `copy_out`; combínase co conxunto de conexións limitado `Pool` para illar transaccións concurrentes
- Caché de sentenzas precompiladas, descodificación de columnas de resultado binario e desduplicación en unha soa pasada con `@lru.Lru`: as sentenzas SQL coa mesma forma almacénanse en caché por fragmentos segundo o OID dos parámetros; ao engadir unha táboa á caché pola primeira vez, `result_formats` calcúlase previamente segundo `@pg_proto.supports_binary_result`; ao executar unha coincidencia en caché, solicítase o formato binario de resultado para as columnas cunha capacidade nativa de descodificación binaria, mentres que para os tipos personalizados de `type_map` ou as columnas de data e hora manténsese o formato de texto; durante un arranque en frío con SQL idéntico, `@rt.Waiter` agrupa as solicitudes de precompilación; ao eliminar elementos da caché, as mensaxes `Close(S)` combínanse nunha única ida e volta para a nova sentenza
- Protección do estado da transacción: impide enviar `BEGIN`, `COMMIT` ou `ROLLBACK` sen envolver en `with_tx`; se se produce unha excepción dentro de `with_tx` ou unha cancelación externa de `@rt.race`, envíase ROLLBACK na zona non cancelable

## Descrición das interfaces

### Configuración e cliente de un só nodo

- `Config::from_url(url)`: análise de cadeas de conexión `postgres://` / `postgresql://`, admite `sslmode` (`prefer` / `allow` configuran `tls_optional`; se o servidor rexeita TLS, retrocede a texto plano; `require` / `verify-*` esixen TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` e `auto_pipeline`; `Config` tamén admite a configuración de `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` e `dialer`
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: estrutura de notificación asíncrona que inclúe `pid`, `channel` e `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`：Grupo de conexións asíncronas acoutado baseado en semáforos, compatible con `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` e que implementa `Executor`
- `Executor`, `Tx`, `QueryResult` e `Row`: quen implemente `Executor` só precisa fornecer `query` e `simple_query`; `query_one` e `exec` ofrecen unha implementación predeterminada baseada en `query`

### Cliente de pares de alta dispoñibilidade e tipos de erro

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: reutiliza o modelo de configuración dun único nodo mediante `node : Config` e combínao co conxunto de nodos pares e cos parámetros de retroceso e cobertura, xestionados por [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: implementa `Executor` para o enrutamento de só lectura e fornece `query_scalar`, para que a lóxica de repositorio poida cambiar a nodos escravos pares ou á mesma instancia primaria
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; fornece os métodos `is_transport()` e `message()`

A codificación e decodificación do protocolo subxacente véxase en [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Probas con contedores locais

O directorio inclúe un ambiente de proba de PostgreSQL SCRAM-SHA-256 con dous nodos; véxase [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Estableza `ANYDB_LIVE_DOCKER=1` e execute `moon test --target native pg` para poder realizar probas de integración de extremo a extremo cunha base de datos real.
