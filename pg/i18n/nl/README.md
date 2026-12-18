# pg

Een volledig in MoonBit geïmplementeerde asynchrone PostgreSQL-client, gebaseerd op gedeelde pipelines en een transportlaag die Native- en Cloudflare Workers `cloudflare:sockets` Wasm-GC-doelen ondersteunt.

Ondersteunt SCRAM-SHA-256 / MD5 / platte tekst-authenticatie, Direct TLS en StartTLS-upgrade, gelijktijdige pipelineverzoeken, `with_tx`-transacties met exclusieve automatische terugdraaiing, een vooraf gecompileerde statementcache met vaste capaciteit gebaseerd op `@lru.Lru`, samenvoeging van vooraf gecompileerde statements bij cache-misses via één enkele heen-en-weer-communicatie, asynchrone `LISTEN` / `NOTIFY`-kennisgevingskanalen, een begrensde verbindingspool (`Pool`) en failover en parallelle verbindingspogingen tussen meerdere peers (`PeerClient` en `ReadOnly`).

## Gebruiksvoorbeeld

Importeer in `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Maak verbinding met een enkele PostgreSQL-instantie via een verbindingsstring en voer gelijktijdige queries en transacties uit:

```moonbit
// Configureer via een URI en laat with_client automatisch de sluiting beheren
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Gelijktijdig pipeline-hergebruik en cache-treffers voor vooraf gecompileerde statements binnen dezelfde verbinding
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Exclusieve transactie: bij een fout in de functie of asynchrone annulering stuurt protect_from_cancel een ROLLBACK
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Schakel high-availability-routing en alleen-lezen herpogingen in voor meerdere PostgreSQL-peers:

```moonbit
// Ondersteunt het parsen van met komma's gescheiden multi-node verbindingsstrings en parallelle verbindingspogingen
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() omhult de Executor-interface en schakelt bij een verbroken transport over en probeert veilig opnieuw
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Schrijfqueries worden na een verbroken verbinding niet stilletjes opnieuw uitgevoerd
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Ontwerp voor prestatieoptimalisatie

- Gedeelde [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` voor full-duplex micro-batchsamenvoeging (`auto_pipeline` staat standaard aan en kan via `auto_pipeline` en `auto_pipeline_limit` worden aangepast of uitgeschakeld): gelijktijdige verzoeken op dezelfde verbinding worden door de scheduler in micro-batches samengevoegd en verzonden; responsen worden in de Leader-Follower-leescoroutines in de juiste volgorde teruggeplaatst
- Out-of-band query-annulering en observabiliteit: `Client` legt tijdens de handshake `BackendKeyData` vast en kan via `cancel_query()` een `CancelRequest` sturen om trage serverqueries te annuleren. Ondersteunt tijdsgestuurde annulering via `cancel_on_timeout` en het registreren van SQL-uitvoeringstijden met de `on_query`-hook
- `COPY`-streaming voor import en export: via een exclusief kanaal worden `copy_in` voor batchgewijs schrijven en `copy_out` voor frame-voor-frame callback-output synchroon ondersteund, geïsoleerd van gelijktijdige transacties door de begrensde verbindingspool `Pool`
- `@lru.Lru`-cache voor vooraf gecompileerde statements, decodering van binaire resultaatkolommen en single-flight-deduplicatie: SQL met dezelfde structuur wordt op basis van de OID van de parameters in shards gecached en de vooraf gecompileerde statement-handles worden bewaard; wanneer voor het eerst in de cache wordt opgenomen, worden `result_formats` vooraf berekend op basis van `@pg_proto.supports_binary_result`. Bij een cache-hit tijdens uitvoering worden voor kolommen met native binaire decodering binaire resultaatformaten aangevraagd, terwijl voor aangepaste `type_map`-kolommen of datum- en tijdkolommen het tekstformaat behouden blijft; bij gelijktijdige cold starts van dezelfde SQL worden vooraf gecompileerde aanvragen samengevoegd via `@rt.Waiter`; bij het verwijderen uit de cache wordt het `Close(S)`-bericht samengevoegd met de nieuwe statement in één enkele heen-en-weer-communicatie
- Bescherming van de transactiestatus: voorkomt het verzenden van losse `BEGIN`, `COMMIT` en `ROLLBACK` buiten `with_tx`; als er binnen `with_tx` een uitzondering optreedt of `@rt.race` extern wordt geannuleerd, wordt `ROLLBACK` teruggestuurd binnen het niet-annuleerbare gebied

## Interfacebeschrijving

### Configuratie en single-node-client

- `Config::from_url(url)`: analyse van `postgres://` / `postgresql://`-verbindingsstrings, met ondersteuning voor `sslmode` (`prefer` / `allow` stelt `tls_optional` in en valt terug op onversleutelde communicatie als de server TLS weigert; `require` / `verify-*` vereist TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` en `auto_pipeline`; `Config` ondersteunt daarnaast `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` en `dialer`-configuratie
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: structuur voor asynchrone meldingen, met `pid`, `channel` en `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: begrensde asynchrone verbindingspool gebaseerd op semaforen, die `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()` en `close()` ondersteunt en `Executor` implementeert
- `Executor`, `Tx`, `QueryResult`, `Row`: implementators van `Executor` hoeven alleen `query` en `simple_query` te bieden; `query_one` en `exec` bieden een standaardimplementatie op basis van `query`.

### Hoogbeschikbare peer-clients en fouttypes

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: via `node : Config` wordt het configuratiesjabloon voor een enkele node hergebruikt en in combinatie met de verzameling peer-nodes en backoff- en hedgingparameters door [peer](https://github.com/anydb-run/api/tree/main/peer) gecoördineerd.
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: implementeert `Executor` voor read-only routing en biedt `query_scalar`, zodat de repositorylogica kan overschakelen naar een peer-replica of dezelfde master-instantie.
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; biedt de methoden `is_transport()` en `message()`.

Zie [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto) voor de codering en decodering van het onderliggende protocol.

## Lokale test in containers

De map bevat een testomgeving met twee PostgreSQL-nodes die SCRAM-SHA-256 gebruiken; zie [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Stel `ANYDB_LIVE_DOCKER=1` in en voer `moon test --target native pg` uit om end-to-end-integratietests met een echte database uit te voeren.
