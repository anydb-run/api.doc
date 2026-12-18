# pg

Pura MoonBit-bazita asinhkrona PostgreSQL-kliento, baze sur komuna konduktilo kaj transdona tavolo, subtenanta Native- kaj Cloudflare Workers `cloudflare:sockets` Wasm-GC-celojn.

Subtenas SCRAM-SHA-256 / MD5 / klartekstan aŭtentikon, Direct TLS kaj StartTLS-porvenon, paralelan konduktan peton, `with_tx` ekskluzivan aŭtomatan reirkon de transakcioj, sur `@lru.Lru` bazitan fiks-kapacitan antaŭkompilan sentencaĵ-kason, unu-iran kase-misfita antaŭkompilan kunigon, `LISTEN` / `NOTIFY` asinkronajn aviz-kanalojn, limigitan konekt-pelon (`Pool`) kaj multi-paran faliĝon kun hedge-establadon (`PeerClient` kaj `ReadOnly`).

## Uzaj ekzemploj

En `moon.pkg` alportu:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Per konektaĵo-linio konektu al solnoda PostgreSQL kaj plenumu paralelan enketon kaj transakciojn:

```moonbit
// Konstru konfiguron per URI kaj uzu with_client por aŭtomate administrita fermaĵo
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Paralela kondukta reuzo kaj antaŭkompila kasa trafado sam konekto
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Ekskluziva transakcio: kiam funkcio jetas eraron aŭ renkontas asinkronan nuligon, sendu ROLLBACK tra protect_from_cancel
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Aktivigu alte-utileblan rotradon kaj nur-legan reprovon por multi-paraj PostgreSQL-nodoj:

```moonbit
// Subtenas komo-disigitan multi-nodan konektaĵo-linian analizon kaj hedge-establadon
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() enkapsulas la Executor-interfejon; ĉe transdona interrupto, faliĝas kaj sekure reprowas
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Skribaj enketoj ne estas ĉas-pere rebazataj post interrupto
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Presto-optimiza dezajno

- Komuna [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` plenduple miksaŭta kunigo (`auto_pipeline` estas defaŭlte ŝaltita, eblas regi aŭ fermi tra `auto_pipeline` kaj `auto_pipeline_limit`): paralelaj petoj sur sama konekto estas sendataj kiel skedulataj miksaŭtoj, kaj respondoj estas relokataj laŭ linia ordo en Leader-Follower-lega koferciono
- Ekster-banda enket-nuligo kaj observebleco: `Client` registras `BackendKeyData` dum la mansak-komuna fazo; per `cancel_query()` eblas sendi `CancelRequest` por nuligi servan malrapidan enketon; subtenas `cancel_on_timeout` horloĝ-nuligon kaj `on_query` kromhokon por registri SQL-daŭron
- `COPY` flua importo-eksporto: per ekskluziva kanalo sinkrone subtenas `copy_in` lota skribo kaj `copy_out` kadro-post-kadro-kaŝback eligo, kun limigita konekta pelo `Pool` por izoli paralelajn transakciojn
- `@lru.Lru` antaŭkompila sentencaĵ-kaso, binara rezult-kolumna dekodado kaj sola-foja demuligo: samforma SQL laŭ parametroa OID ŝarĝas antaŭkompilajn pozojn; ĉe unua kasa enmeto, laŭ `@pg_proto.supports_binary_result` antaŭkomputas `result_formats`; ĉe kasa trafado, kolumnoj kun naturo binara dekodado petas binaran rezulta formon, dum ĉuaj `type_map` aŭ datuma/tempa kolumnoj konservas tekstformon; paralela malvarma starto de sama SQL tra `@rt.Waiter` kunigas antaŭkompilajn petojn; ĉe kasa elmetado, `Close(S)` mesaĝoj estas kunigitaj en sola-ira de nova sentencaĵo
- Transakcia stato-protektado: malpermas sendi senpagajn `BEGIN`, `COMMIT`, `ROLLBACK` ekster `with_tx`; ĉe anomalio interne de `with_tx` aŭ ekster `@rt.race` nuligo, sendas `ROLLBACK` en ne-nuligebla zono

## Interfacaj specoj

### Konfiguro kaj solnoda kliento

- `Config::from_url(url)`: `postgres://` / `postgresql://` konektaĵo-linia analizo, subtenas `sslmode` (`prefer` / `allow` setas `tls_optional`, se servilo rifuzas TLS, falas al klarteksto; `require` / `verify-*` postulas TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` kaj `auto_pipeline`; `Config` plie subtenas `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` kaj `dialer` konfiguron
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: asinkrona aviz-strukturo, enhavanta `pid`, `channel`, `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: semaforo-bazita limigita asinkrona konekta peloj, subtenas `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` kaj implementas `Executor`
- `Executor`, `Tx`, `QueryResult`, `Row`: La realiganto de `Executor` bezonas nur provizi `query` kaj `simple_query`; `query_one` kaj `exec` havas defaŭltajn realigojn bazitajn sur `query`

### Altpostececaj egalfamilaj klientoj kaj erartipoj

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: Per `node : Config` oni reuzas la ŝablonon de ununoda agordo, kaj kombinas ĝin kun la kolekto de egalfamilaj nodoj kaj la parametroj por prokrastado kaj ĝirdado, ordigitaj per [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: Realigas `Executor` por nur-legaj vojoj kaj provizas `query_scalar`, por ke la logiko de la deponejo povu ŝanĝi inter egalfamilaj sekvaj nodoj aŭ la sama ĉefa instanco
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`, provizas la metodojn `is_transport()` kaj `message()`

Pri la kodado kaj malkodado de la suba protokolo, vidu [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Loka testado per ujoj

La katalogo enhavas testmedion kun du PostgreSQL-nodoj uzantaj SCRAM-SHA-256; vidu [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Metu `ANYDB_LIVE_DOCKER=1` kaj rulu `moon test --target native pg` por plenumi finfinajn integrajn testojn kontraŭ realaj datumbazoj.
