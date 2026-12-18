# pg

Puur MoonBit-geïmplementeerde asinkroon PostgreSQL-kliënt, gebaseer op 'n gedeelde pyplyn en oordraglaag wat Native en Cloudflare Workers `cloudflare:sockets` Wasm-GC doelewitte ondersteun.

Ondersteun SCRAM-SHA-256 / MD5 / plainteks-outentikasie, Direkte TLS en StartTLS-opgradering, konkurrente pyplynversoeke, `with_tx` eksklussiewe outomatiese-terugspoel transaksies, 'n `@lru.Lru`-gebaseerde fiksgrootte-voorafgecompileerde-stasementkas, enkele rondtrip-kasvermiste voorafkompilering-samevoeging, `LISTEN` / `NOTIFY` asinkroonse kennisgewingkanale, begrenste verbindingpoel (`Pool`) sowel as multi-peer-foutoorgang en ge-hedgeerde verbindingoprigting (`PeerClient` en `ReadOnly`).

## Gebruiksvoorbeelde

Intrek in `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Verbind na 'n enkelnode-PostgreSQL via 'n verbindingsreeks en voer konkurrente navrae en transaksies uit:

```moonbit
// Bou 'n konfigurasie vanaf 'n URI en gebruik with_client vir outomatiese beheerde afsluiting
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Konkurrente pyplynersiering en voorafgecompileerde-kas-tref binne dieselfde verbinding
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Eksklussiewe transaksie: indien 'n funksie 'n fout gooi of 'n asinkroonse kansellering ondervind, word ROLLBACK via protect_from_cancel gestuur
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Aktiveer hoë-beskikbaarheidsruterings en slegs-lees-hersake vir multi-peer PostgreSQL-node:

```moonbit
// Ondersteun komma-geskeide multi-node-verbindingsreeks-ontleding en ge-hedgeerde verbindingoprigting
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() inkapsel die Executor-koppelvlak; skakel oor na foutoorgang en herhaal veilig by oordragverbreking
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Skryfnavrae word nie stilswendig herhaal nie na 'n verbreekte lyn
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Prestasie-optimalisering-ontwerp

- Gedeelde [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` heeltduppleks-mikro-batch-samevoeging (`auto_pipeline` is as verstek ingeskakel; kan via `auto_pipeline` en `auto_pipeline_limit` verstel of afgeskakel word): konkurrente versoeke op dieselfde verbinding word deur skeduleerstuk-mikro-bat-skrif-samevoegings uitgevoer; response word in die Leader-Follower-lees-koroutine in lyn-ordening teruggeplaas
- Buitelyns-navraag-kansellering en waarnembaarheid: `Client` registreer `BackendKeyData` tydens die handskudfas; `CancelRequest` kan via `cancel_query()` gestuur word om stadige bedienerkantsnavrae te stop; ondersteun `cancel_on_timeout`-tydgestuurde kansellering en `on_query`-hakie om SQL-duur te log
- `COPY`-stroomende in- en uitvoer: via 'n eksklussiewe kanaal gesinkroniseer, ondersteun `copy_in`-batch-skryf en `copy_out`-raam-tot-raam-terugroep-uitvoer, saam met begrenste verbindingpoel `Pool` om konkurrente transaksies te isoleer
- `@lru.Lru`-voorafgecompileerde-stasementkas, binêre resultaatkolom-dekodering en enkelvlieg-deglikkonding: dieselfde vorm SQL word per parameter-OID-fiksje van voorafgecompileerde handvatsels gekas; by eerste tabel-oprigting in die kas word `result_formats` gebaseer op `@pg_proto.supports_binary_result` voor-bereken, en by kas-tref-uitvoering word binêre resultaatformaat vir kolomme met inheemse binêre dekodeerkrag gevra terwyl aangepaste `type_map`- of datum-tyd-kolomme teksformaat behou; konkurrente koue-opstart van dieselfde SQL word via `@rt.Waiter` voorafkompileringversoeke saamgevoeg; by kas-evaksie word `Close(S)`-pakkette ingevoeg in die enkele rondtrip van die nuwe stasement
- Transaksie-toestandbeskerming: belet die stuur van naak `BEGIN`, `COMMIT`, `ROLLBACK` buite `with_tx`; indien 'n uitzondering binne `with_tx` voorkom of 'n eksterne `@rt.race`-kansellering plaasvind, word `ROLLBACK` in 'n nie-kanselleerbare sone gestuur

## Koppelvlakbeskrywing

### Konfigurasie en enkelnode-kliënt

- `Config::from_url(url)`: `postgres://` / `postgresql://`-verbindingsreeks-ontleding, ondersteun `sslmode` (`prefer` / `allow` stel `tls_optional` in; bedienerkante-afwyzing van TLS val terug na plainteks; `require` / `verify-*` vereis TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` en `auto_pipeline`; `Config` ondersteun addisioneel `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` en `dialer`-konfigurasie
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: asinkroonse kennisgewingstruktuur, bevat `pid`, `channel`, `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: semaforgebaseerde begrenste asinkroonse verbindingpoel, ondersteun `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` en implementeer `Executor`
- `Executor`, `Tx`, `QueryResult`, `Row`: `Executor`-implementeerders hoef slegs `query` en `simple_query` te verskaf; `query_one` en `exec` bied standaardimplementerings op basis van `query`

### Hoogbeskikbaarheid-gelykwaardige kliënt en fouttipes

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: Hergebruik die enkelnootkonfigurasiesjabloon via `node : Config` en kombineer dit met die gelykwaardige nootoorsig en terugtrek- en hedge-parameters vir skedulering deur [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: Implementeer `Executor` vir lees-enkele roetes en verskaf `query_scalar` sodat opslaglogika na gelykwaardige leesreplicas of dieselfde hoofinstansie kan oorskakel
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; verskaf `is_transport()` en `message()`-metodes

Vir die kodeer- en ontkodeerwerk van die onderliggende protokol, sien [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Plaaslike houer-toetse

Die gids bevat 'n twee-noot PostgreSQL SCRAM-SHA-256-toetsomgewing, sien [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Stel `ANYDB_LIVE_DOCKER=1` in en voer `moon test --target native pg` uit om werklike eind-tot-eind-integrasietoetse met die databasis uit te voer.
