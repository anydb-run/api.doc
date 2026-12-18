# pg

Klient PostgreSQL asinkron i implementuar plotësisht me MoonBit, i bazuar në tuba të përbashkët dhe shtresë transmetimi që mbështet objektivat Wasm-GC Native dhe `cloudflare:sockets` të Cloudflare Workers.

Mbështet autentikimin SCRAM-SHA-256 / MD5 / tekst të thjeshtë, përditësimin me TLS të drejtpërdrejtë dhe StartTLS, kërkesat paralele përmes tubave, transaksionet me `with_tx` që kryejnë automatikisht rollback ekskluziv, një kështjellë parashkruar me kapacitet të caktuar bazuar në `@lru.Lru`, bashkimin e kërkesave parashkruara kur kështjella dështon në një udhëtim vetëm, kanalin asinkron të njoftimeve `LISTEN` / `NOTIFY`, një grup lidhjesh me kufizim (`Pool`), si dhe kalimin e dështimit dhe krijimin e lidhjeve kundërbalancuese midis shumë pikash përfundimtare (`PeerClient` dhe `ReadOnly`).

## Shembull përdorimi

Importoni në `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Lidhuni me një PostgreSQL të vetëm përmes vargut të lidhjes dhe ekzekutoni kërkesa dhe transaksione paralele:

```moonbit
// Ndërtoni konfigurimin përmes URI-së dhe përdorni `with_client` për menaxhimin automatik të mbylljes
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Ripërdorimi paralel i tubave dhe goditjet e kështjellës së parashkruar brenda së njëjtës lidhje
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Transaksion ekskluziv: kur funksioni hedh një gabim ose përballet me anullim asinkron, dërgohet `ROLLBACK` përmes `protect_from_cancel`
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Aktivizoni rrugëtimin me disponueshmëri të lartë dhe ripërpjekjet për lexim vetëm për nyje PostgreSQL me shumë pika përfundimtare:

```moonbit
// Mbështet analizimin e vargut të lidhjes me shumë nyje të ndara me presje dhe krijimin e lidhjeve kundërbalancuese
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // `read_only()` mbështjell ndërfaqen `Executor`; kur transmetimi ndërpritet, kalon te një nyje tjetër dhe ripërpjeket në mënyrë të sigurt
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Kërkesat shkrimore nuk ripërsëriten në heshtje pas ndërprerjes së lidhjes
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Projektim për optimizimin e performancës

- Ndajmë [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` mikrobërthie dydrejtimeshme (`auto_pipeline` është i aktivizuar si parazgjedhje; mund të rregullohet ose çaktivizohet përmes `auto_pipeline` dhe `auto_pipeline_limit`): kërkesat konkurrente në të njëjtën lidhje dërgohen të bashkuara në mikrobërthie shkruese sipas copave të orkestrimit, ndërsa përgjigjet rreshtohen sipas rendit të vijës në korutinat e leximit Leader-Follower
- Anulimi i kërkesave jashtë shtesë dhe dukshmëria: `Client` regjistron `BackendKeyData` gjatë fazës së dorëzimit; mund të dërgojë `CancelRequest` përmes `cancel_query()` për të ndaluar kërkesat e ngadalta në server; mbështet anulimin me afat përmes `cancel_on_timeout` dhe kancelën `on_query` për regjistrimin e kohëzgjatjes së SQL
- Import/eksport rrjedhës me `COPY`: përmes kanali ekskluziv sinkron mbështet shkrim në masë me `copy_in` dhe dalje me thirrje kthimje kuadër-pas-kuadri me `copy_out`, duke i izoluar transaksionet konkurrente me anë të rezervuarit me kufi `Pool`
- `@lru.Lru` arkivi i porosive të parakompiluara, dekodimi i kolonave të rezultateve binare dhe eliminimi i duplicatave me një kalim: SQL me të njëjtën formë arkivohet sipas fragmenteve OID të parametrave; gjatë hyrjes së parë në arkiv, `result_formats` llogariten paraprakisht sipas `@pg_proto.supports_binary_result`; gjatë ekzekutimit me përputhje në arkiv, kërkohet formati binar për kolonat me aftësi natyrale dekodimi binare, ndërsa për `type_map` të personalizuar ose kolonat e datës/orës ruhet formati tekstual; gjatë nisjes së ftohtë konkurrente të të njëjtës SQL, kërkesat e parakompilimit bashkohen me `@rt.Waiter`; gjatë largimit nga arkivi, mesazhet `Close(S)` bashkohen në një kalim të vetëm të porosive të reja
- Mbrojtja e gjendjes së transaksionit: ndalon dërgimin e komandave të zhveshura `BEGIN`, `COMMIT`, `ROLLBACK` jashtë `with_tx`; kur brenda `with_tx` ndodh një përjashtim ose kur një `@rt.race` i jashtëm anulohet, dërgohet `ROLLBACK` në zonën e papërthimshme

## Përshkrimi i ndërfaqes

### Konfigurimi dhe klienti i vetëm

- `Config::from_url(url)`: analizimi i vargut të lidhjes `postgres://` / `postgresql://`, me mbështetje për `sslmode` (`prefer` / `allow` vendos `tls_optional`, kur serveri refuzon TLS kthehet te tekst i thjeshtë; `require` / `verify-*` kërkon TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` dhe `auto_pipeline`; `Config` mbështet gjithashtu `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` dhe konfigurimin `dialer`
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: strukturë e njoftimit asinkron, përmban `pid`, `channel`, `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: rezervuar lidhjesh asinkrone me kufizim, i bazuar në semaforë, mbështon `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` dhe implementon `Executor`
- `Executor`, `Tx`, `QueryResult`, `Row`: Implementuesi i `Executor` duhet të ofrojë vetëm `query` dhe `simple_query`; `query_one` dhe `exec` ofrojnë implementime parazgjedhëse bazuar në `query`

### Klientë peer me disponueshmëri të lartë dhe llojet e gabimeve

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: Ripërdor modelin e konfigurimit për një nyje të vetme përmes `node : Config` dhe, duke u kombinuar me koleksionin e nyjeve peer, si dhe parametrat e terheqjes dhe të hedhjes, koordinohet nga [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: Implementon `Executor` për rrugëtimin vetëm-lexim dhe ofron `query_scalar`, duke i mundësuar logjikës së depozitës të kalojë te një nyje peer e poshtme ose te e njëjta instancë kryesore
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; ofron metodat `is_transport()` dhe `message()`

Për kodimin dhe dekodimin e protokollit bazë, shihni [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Testimi lokal me kontejnerë

Direktoria përmban një mjedis testimi PostgreSQL SCRAM-SHA-256 me dy nyje; shihni [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Vendosni `ANYDB_LIVE_DOCKER=1` dhe ekzekutoni `moon test --target native pg` për të kryer testet e integrimetit skaj-me-skaj me baza të vërteta të dhënash.
