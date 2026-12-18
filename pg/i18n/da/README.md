# pg

Asynkron PostgreSQL-klient implementeret udelukkende i MoonBit, som via delte pipelines og transportlaget understøtter Native- og Cloudflare Workers `cloudflare:sockets`-mål med Wasm-GC.

Understøtter SCRAM-SHA-256 / MD5 / klartekstgodkendelse, Direct TLS og StartTLS-opgradering, samtidige pipelineforespørgsler, eksklusive transaktioner med automatisk tilbagevridning via `with_tx`, en forudkompileringsscache med fast kapacitet baseret på `@lru.Lru`, sammenlægning af forudkompilering ved cache-misses i én tur-retur, asynkrone meddelelseskanaler via `LISTEN` / `NOTIFY`, en begrænset forbindelsespulje (`Pool`) samt failover og hedge

## Brugseksempel

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Forbind til en enkelt PostgreSQL-instans via en forbindelsesstreng og udfør samtidige forespørgsler og transaktioner:

```moonbit
// Byg konfiguration via URI og brug with_client til automatisk håndtering af lukning
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Genbrug af samtidige pipelines og cachehit for forberedte forespørgsler i samme forbindelse
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Eksklusiv transaktion: sender ROLLBACK via protect_from_cancel, når funktionen kaster en fejl eller udsættes for asynkron annullering
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Aktivér højtilgængelighedsrouting og skrivebeskyttede genforsøg for flere PostgreSQL-peer-noder:

```moonbit
// Understøtter parsing af kommaseparerede forbindelsesstrenge til flere noder og hedging af forbindelsesoprettelse
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() indkapsler Executor-grænsefladen og udfører failover og sikre genforsøg, når transporten afbrydes
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Skriveforespørgsler genafspilles ikke lydløst efter forbindelsesafbrydelse
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Design for ydeevneoptimering

- Delt [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` fuldduplex mikrobatch-sammenlægning (`auto_pipeline` er slået til som standard og kan justeres eller slås fra via `auto_pipeline` og `auto_pipeline_limit`): samtidige forespørgsler på samme forbindelse sendes samlet via planlagte mikrobatch-skrivninger, og svar genplaceres i leder-følger-læsekorutiner i ledningsrækkefølge
- Out-of-band forespørgselsannullering og observerbarhed: `Client` registrerer `BackendKeyData` under handshake, kan via `cancel_query()` sende `CancelRequest` for at afbryde langsomme forespørgsler på serveren og understøtter tidsbestemt annullering med `cancel_on_timeout` samt `on_query`-hook til at registrere SQL-køretid
- `COPY` streaming-import og -eksport: via en eksklusiv kanal understøttes synkront `copy_in` batchskrivning og `copy_out` frame-for-frame callback-output, kombineret med den afgrænsede forbindelsespulje `Pool` til at isolere samtidige transaktioner
- `@lru.Lru` cache for prækompilerede statements, binær resultatkolonne-dekodning og singleflight-deduplicering: SQL med samme form cacher prækompilerede handles shardet efter parameter-OID'er; når en tabel første gang oprettes og indsættes i cachen, forudberegnes `result_formats` ud fra `@pg_proto.supports_binary_result`; ved cachehit under udførelse anmodes om binært resultatformat for kolonner med indbygget binær dekodningsevne, mens tekstformat bevares for brugerdefinerede `type_map` eller dato-/tidskolonner; ved samtidig koldstart af samme SQL sammenlægges prækompileringsanmodninger via `@rt.Waiter`; ved cacheudskiftning sammenlægges `Close(S)`-meddelelsen i den nye sætnings enkelte round trip
- Transaktionstilstandsbeskyttelse: forhindrer afsendelse af rå `BEGIN`, `COMMIT`, `ROLLBACK` uden for `with_tx`; hvis der opstår en undtagelse inde i `with_tx` eller ved ekstern `@rt.race`-annullering, sendes `ROLLBACK` i et ikke-annullerbart område

## Grænsefladebeskrivelse

### Konfiguration og standalone-klient

- `Config::from_url(url)`: parsing af `postgres://` / `postgresql://`-forbindelsesstrenge, understøtter `sslmode` (`prefer` / `allow` sætter `tls_optional`, falder tilbage til klartekst hvis serveren afviser TLS; `require` / `verify-*` kræver TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` og `auto_pipeline`; `Config` understøtter desuden `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` og `dialer`-konfiguration
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: asynkron notifikationsstruktur, indeholder `pid`, `channel`, `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: semaforbaseret afgrænset asynkron forbindelsespulje, understøtter `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` og implementerer `Executor`
- En `Executor`-implementering skal blot levere `query` og `simple_query`; `query_one` og `exec` leveres som standardimplementeringer baseret på `query`

### Højtilgængelige peer-klienter og fejltyper

- Genbruger skabelonen til enkelt-nodekonfigurationer via `node : Config` og kombinerer den med samlingen af peer-noder samt backoff- og hedgingparametre; koordineres af [peer](https://github.com/anydb-run/api/tree/main/peer)
- `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- Implementerer `Executor` til read-only-routing og leverer `query_scalar`, så lagerlogikken kan skifte mellem peer-replikoder eller den samme primære instans
- `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`. Tilbyder metoderne `is_transport()` og `message()`

Se [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto) for kodning og afkodning af underliggende protokoller.

## Lokale containerbaserede test

Kataloget indeholder et testmiljø med to PostgreSQL-noder med SCRAM-SHA-256; se [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Sæt `ANYDB_LIVE_DOCKER=1` og kør `moon test --target native pg` for at udføre end-to-end-integrationstest mod en faktisk database.
