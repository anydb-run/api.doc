# pg

En asynkr PostgreSQL-klient implementert i ren MoonBit, som basert på delte piper og transportsjikt støtter Native og Cloudflare Workers `cloudflare:sockets` Wasm-GC-mål.

Støtter SCRAM-SHA-256 / MD5 / klartekstautentisering, Direct TLS og StartTLS-oppgradering, parallelle piperforespørsler, `with_tx` eksklusive transaksjoner med automatisk tilbakering, kapasitetsbegrenset forhåndskompilert uttalelseskasse basert på `@lru.Lru`, enkelttilgangs kassemiss-forhåndskompilert sammenmerging, `LISTEN` / `NOTIFY` asynkrone notifikasjonskanaler, begrens tilkoblingspool (`Pool`) samt flerpeere failover og hedge-tilkobling (`PeerClient` og `ReadOnly`).

## Brukesksempel

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Tilkobling til standalone PostgreSQL via tilkoblingsstreng og utføring av parallelle forespørsler og transaksjoner:

```moonbit
// Bygg konfigurasjon via URI og la with_client automatisk ivareta lukking
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Parallel pipe-renting og forhåndskompilert kassehit på samme tilkobling
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Eksklusiv transaksjon: ved feil eller asynkron kansellering sendes ROLLBACK via protect_from_cancel
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Aktivert høytilgjengelighetsruting og skriveleste gjentakelser for flere peere PostgreSQL-noder:

```moonbit
// Støtter parsing av komma-separert fler-nodet tilkoblingsstreng og hedge-tilkobling
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() inkapsulerer Executor-grensesnittet, feilover og trygt gjenta ved transportbrudd
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Skriveforespørsler gjentas ikke stillestikkende etter tilkoblingsbrudd
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Ytelsesoptimaliseringsdesign

- Delte [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` full-duplex mikrobatch-sammenmerging (`auto_pipeline` standardaktiv, kan justeres eller deaktiveres via `auto_pipeline` og `auto_pipeline_limit`): parallelle forespørsler på samme tilkobling sendes ut via scheduling-slice mikrobatch-skriftmerging, svar plasseres i rekkefølge i Leader-Follower lesende koroutiner
- Bånd-utenfor forespørgsel-kansellering og observerbarhet: `Client` registrerer `BackendKeyData` i håndtrykkfasen, kan sende `CancelRequest` via `cancel_query()` for å avbryte serverens langsomme forespørsler, støtter `cancel_on_timeout` tidsbetinget kansellering og `on_query`-hook for logging av SQL-varighet
- `COPY` streamppe import/eksport: ekskluxiv kanal med synkronisert støtte for `copy_in` batchskrift og `copy_out` ramme-for-ramme callback-utdata, i kombinasjon med begrens tilkoblingspool `Pool` for isolering av parallelle transaksjoner
- `@lru.Lru` forhåndskompilert setningsbuffer, binær dekoding av resultatkolonner og single-flight-deduplisering: SQL med samme form cached pr. parameter-OID-shard; ved første oppføring i bufferen forhåndsberegnes `result_formats` basert på `@pg_proto.supports_binary_result`, ved buffer-treff kreves binært resultatformat for kolonner med innfødt binær dekoding, mens tilpasset `type_map` eller dato/tid-kolonner beholder tekstformat; ved parallell kaldstart med samme SQL samles forhåndskompileringsspørringer via `@rt.Waiter`; ved evikering av buffer slås `Close(S)`-meldinger sammen med den nye setningens enkeltrunde
- Transaksjonsstatusbeskyttelse: hindrer sending av rene `BEGIN`, `COMMIT`, `ROLLBACK` utenfor `with_tx`; ved unntak innenfor `with_tx` eller eksternt `@rt.race`-avbrytelse sendes `ROLLBACK` i ikke-avbryttbart område

## Grensesnittbeskrivelse

### Konfigurasjon og enkeltmaskinklient

- `Config::from_url(url)`: parsing av `postgres://` / `postgresql://`-tilkoblingsstrenger, støtter `sslmode` (`prefer` / `allow` setter `tls_optional`, ved avvisning av TLS fra tjener tilbakes til ren tekst; `require` / `verify-*` krever TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` og `auto_pipeline`; `Config` støtter i tillegg `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` og `dialer`-konfigurasjon
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: asynkron notifikasjonsstruktur som inneholder `pid`, `channel` og `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: begrenset asynkron tilkoblingspool basert på semaforer, støtter `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` og implementerer `Executor`
- `Executor`, `Tx`, `QueryResult`, `Row`: Implementasjon av `Executor` krever kun `query` og `simple_query`; `query_one` og `exec` har standardimplementeringer basert på `query`

### Peer-klient for høyt tilgjengelighet og feiltyper

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: Gjenbruker enkelt-node-konfigurasjonsmalen via `node : Config`, kombinerer peer-nodesamlingen med backoff- og hedge-parametre, skeduleres av [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: Implementerer `Executor` for kun-les-rutining og tilgir `query_scalar`, slik at lagerlogikk kan bytte mellom peer-replikaer eller samme primærinstans
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; tilgjengeliggjør `is_transport()`- og `message()`-metoder

Protokollkoding og -avkoding på lavt nivå: se [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Lokal container-test

Mappen inneholder et to-nodes PostgreSQL SCRAM-SHA-256-testmiljø, se [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Sett `ANYDB_LIVE_DOCKER=1` og kjør `moon test --target native pg` for å kjøre sanne ende-til-ende integrasjonstester mot databasen.
