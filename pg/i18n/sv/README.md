# pg

En asynkron PostgreSQL-klient implementerad helt i MoonBit med stöd för Native- och Cloudflare Workers `cloudflare:sockets` Wasm-GC-mål via delade pipelines och transportlager.

Stöder SCRAM-SHA-256 / MD5 / klartextautentisering, Direct TLS och StartTLS-uppgradering, samtidiga pipeline-anrop, exklusiva transaktioner med automatisk återställning via `with_tx`, förkompileringssatscache med fast kapacitet baserad på `@lru.Lru`, sammanslagning av förkompilering vid cache-miss med en enda tur och retur, asynkrona meddelandekanaler för `LISTEN` / `NOTIFY`, begränsad anslutningspool (`Pool`) samt failover och redundant anslutningsuppbyggnad mellan flera peers (`PeerClient` och `ReadOnly`).

## Användningsexempel

Importera i `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Anslut till en enskild PostgreSQL-instans med en anslutningssträng och kör samtidiga frågor och transaktioner:

```moonbit
// Bygg konfigurationen från en URI och låt with_client hantera stängningen automatiskt
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Återanvändning av samtidiga pipelines och träffar i förkompileringssatscachen inom samma anslutning
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Exklusiv transaktion: om funktionen kastar ett fel eller utsätts för asynkron avbokning skickas ROLLBACK via protect_from_cancel
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Aktivera routning med hög tillgänglighet och skrivskyddade omförsök mot flera PostgreSQL-noder:

```moonbit
// Stöder parsning av anslutningssträngar med flera noder separerade med kommatecken samt redundant anslutningsuppbyggnad
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() kapslar in Executor-gränssnittet, byter nod vid anslutningsavbrott och försöker säkert igen
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Skrivfrågor spelas inte tyst upp igen efter en bruten anslutning
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Design för prestandaoptimering

- Delad [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` för full-duplex mikrobatchning och sammanslagning (`auto_pipeline` är aktiverat som standard och kan justeras eller inaktiveras med `auto_pipeline` och `auto_pipeline_limit`): samtidiga anrop på samma anslutning schemaläggs, mikrobatchas, sammanfogas och skickas, och svaren placeras i rätt ordning i Leader-Follower-läsningskorutinen.
- Avbrott av frågor utanför bandet och observerbarhet: `Client` registrerar `BackendKeyData` under handskakningen och kan skicka en `CancelRequest` via `cancel_query()` för att avbryta långsamma frågor på servern. Stöder tidsinställda avbrott via `cancel_on_timeout` samt `on_query`-krokar för att logga SQL-körningstid.
- Strömmande import och export med `COPY`: via en exklusiv kanal stöds batchinskrivning med `copy_in` och callback-utmatning för varje ram med `copy_out`, i kombination med den begränsade anslutningspoolen `Pool` för att isolera samtidiga transaktioner.
- Förkompileringssatscache med `@lru.Lru`, avkodning av binära resultatkolumner och deduplicering med en enda flygning: SQL med samma struktur cachas som förkompileringshanterare, uppdelade efter parametrarnas OID. När en sats först skapas och läggs i cachen beräknas `result_formats` i förväg utifrån `@pg_proto.supports_binary_result`. Vid cacheträff begärs binärt resultatformat för kolumner som har inbyggd binär avkodningsförmåga, medan anpassade `type_map`-kolumner eller datum- och tidskolumner behåller textformat. Vid samtidiga kallstarter av samma SQL slås förkompileringsförfrågningarna samman med `@rt.Waiter`. Vid cache-urval slås `Close(S)`-meddelanden samman med den nya satsens enda tur och retur.
- Skydd av transaktionstillstånd: förhindrar att nakna `BEGIN`, `COMMIT` eller `ROLLBACK` skickas utanför `with_tx`; om ett undantag uppstår eller en extern `@rt.race`-avbokning sker inom `with_tx` skickas `ROLLBACK` i en sektion som inte kan avbrytas.

## Gränssnittsbeskrivning

### Konfiguration och klient för enskilda instanser

- `Config::from_url(url)`: parsning av anslutningssträngar `postgres://` / `postgresql://`, stöder `sslmode` (`prefer` / `allow` anger `tls_optional` och faller tillbaka till klartext om servern avvisar TLS; `require` / `verify-*` kräver TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` och `auto_pipeline`. `Config` stöder dessutom inställningarna `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` och `dialer`.
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: struktur för asynkrona meddelanden som innehåller `pid`, `channel` och `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: en begränsad asynkron anslutningspool baserad på semaforer som stöder `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()` och `close()` samt implementerar `Executor`.
- `Executor`, `Tx`, `QueryResult`, `Row`: Implementationen av `Executor` behöver endast tillhandahålla `query` och `simple_query`; `query_one` och `exec` tillhandahåller standardimplementationer baserade på `query`

### Hög tillgänglighet med peer-klienter och feltyper

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: Återanvänder mallen för enstaka nodkonfigurationer via `node : Config` och kombinerar den med en samling peer-noder samt parametrar för backoff och hedging, schemalagd av [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: Implementerar `Executor` för skrivskyddad routing och tillhandahåller `query_scalar`, vilket används av lagerlogiken för att växla till en peer-replika eller samma primära instans
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`. Tillhandahåller metoderna `is_transport()` och `message()`

Se [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto) för kodning och avkodning av underliggande protokoll.

## Lokala containerbaserade tester

Katalogen innehåller en testmiljö med två PostgreSQL-noder som använder SCRAM-SHA-256. Se [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Kör `moon test --target native pg` med `ANYDB_LIVE_DOCKER=1` inställt för att utföra ända-till-ända-integrationstester mot en verklig databas.
