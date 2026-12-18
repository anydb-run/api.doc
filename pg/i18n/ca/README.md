# pg

Client asíncron de PostgreSQL implementat íntegrament en MoonBit, construït sobre una canalització compartida i una capa de transport que suporten els objectius Wasm-GC de Native i de Cloudflare Workers `cloudflare:sockets`.

Admet autenticació SCRAM-SHA-256 / MD5 / en text pla, TLS directe i escalada StartTLS, sol·licituds de canalització concurrents, transaccions d'ús exclusiu amb retrocés automàtic (`with_tx`), cau d'ordres precompilades de capacitat fixa basat en `@lru.Lru`, fusió de precompilació en un únic trànsit en cas de no coincidència amb el cau, canals de notificació asíncrons `LISTEN` / `NOTIFY`, piscina de connexions acotada (`Pool`), així com transferència de fallada entre múltiples nuds i connexió amb cobertura creuada (`PeerClient` i `ReadOnly`).

## Exemples d'ús

Introduïu-lo a `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Conecteu a un PostgreSQL mononod mitjançant una cadena de connexió i executeu consultes i transaccions concurrents:

```moonbit
// Construïu la configuració mitjançant un URI i utilitzeu with_client per gestionar el tancament automàtic
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Reutilització concurrent de la canalització dins
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Transacció exclusiva: en cas d'error de la funció o de cancel·lació asíncrona, s'envia ROLLBACK mitjançant protect_from_cancel
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Activació de l'enrutament d'alta disponibilitat i dels reintentos de només lectura per a múltiples nodes de parella PostgreSQL:

```moonbit
// Admet l'analisi de cadenes de connexió de múltiples nodes separades per comes i l'establiment de connexions de cobertura
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() encapsula la interfície Executor; en cas de tall del transport, es fa un canvi de falla i es reintent de manera segura
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Les consultes d'escriptura no es reexecuten en silenci després d'un tall de connexió
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Disseny d'optimització del rendiment

- Compartit [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` de combinació de microlots en bidireccional total (`auto_pipeline` activat per defecte, es pot ajustar o desactivar mitjançant `auto_pipeline` i `auto_pipeline_limit`): les peticions concurrents del mateix connector es graven en microlots per fragments de programari i s'emeten; les responses es reubiquen en ordre de fil al còrrut de lectura Leader-Follower
- Cancel·lació de consultes fora de banda i observabilitat: `Client` registra `BackendKeyData` durant la fase de negociació; es pot enviar `CancelRequest` mitjançant `cancel_query()` per aturar consultes lentes del servidor, i s'admet cancel·lació programada amb `cancel_on_timeout` així com el ganxo `on_query` per registrar el temps d'execució SQL
- Importació i exportació en flux amb `COPY`: mitjançant un canal exclusiu sincronitzat, s'admet l'escriptura per lots de `copy_in` i la sortida per retrocamaada en quadres de `copy_out`, combinat amb el connector de connexions acotat `Pool` per aïllar transaccions concurrents
- Cau de consultes precompilades amb `@lru.Lru`, decodificació de columnes de resultat en binari i deduplicació de sol·licituds concorrents: les consultes SQL de la mateixa forma es cacheen en fragments segons l'OID dels paràmetres; en la primera inserció al cau, es precalcula `result_formats` segons `@pg_proto.supports_binary_result`; en l'execució amb missa al cau, es sol·licita el format de resultat binari per a columnes amb decodificació binària nativa, mentre que les columnes de `type_map` personalitzat o de data i hora mantenen el format text; en fredada concurrent de la mateixa SQL, es fusiona la sol·licitud de precompilació mitjançant `@rt.Waiter`; en l'eliminació del cau, els missatges `Close(S)` es fusionen en un sol viatge de la nova consulta
- Protecció de l'estat de la transacció: s'impedeix enviar `BEGIN`, `COMMIT` o `ROLLBACK` nus fora de `with_tx`; si es produeix una excepció dins de `with_tx` o una cancel·lació externa mitjançant `@rt.race`, es torna a enviar `ROLLBACK` dins d'una zona no cancel·lable

## Descripció de la interfície

### Configuració i client d'un sol node

- `Config::from_url(url)`: anàlisi de cadenes de connexió `postgres://` / `postgresql://`, admet `sslmode` (`prefer` / `allow` establen `tls_optional`, es torna a clar si el servidor rebutja TLS; `require` / `verify-*` exigeixen TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` i `auto_pipeline`; `Config` admet addicionalment la configuració de `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` i `dialer`
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: estructura de notificació asíncrona, inclou `pid`, `channel` i `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: connector de connexions asíncrones acotat basat en semàfors, admet `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` i implementa `Executor`
- `Executor`, `Tx`, `QueryResult` i `Row`: les implementacions d'`Executor` només cal que proporcionin `query` i `simple_query`; `query_one` i `exec` ofereixen implementacions per defecte basades en `query`

### Clients iguals d'alta disponibilitat i tipus d'error

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: reutilitza la plantilla de configuració d'un únic node mitjançant `node : Config` i combina el conjunt de nodes iguals amb els paràmetres de backoff i hedging, gestionats per [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: implementa `Executor` per a l'enrutament de només lectura i proporciona `query_scalar`, de manera que la lògica del repositori pugui canviar a un node esclau igual o a la mateixa instància principal
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; ofereix els mètodes `is_transport()` i `message()`

Per a la codificació i descodificació del protocol subjacent, vegeu [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Proves amb contenidors locals

El directori inclou un entorn de proves de PostgreSQL SCRAM-SHA-256 amb dos nodes; vegeu [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Establiu `ANYDB_LIVE_DOCKER=1` i executeu `moon test --target native pg` per dur a terme proves d'integració de cap a cap amb bases de dades reals.
