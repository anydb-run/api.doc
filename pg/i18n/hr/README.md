# pg

Asinhroni PostgreSQL klijent implementiran isključivo u MoonBitu, s podrškom za Native i Cloudflare Workers `cloudflare:sockets` Wasm-GC ciljeve putem zajedničkih cijevi i transportnog sloja.

Podržava SCRAM-SHA-256 / MD5 / autentikaciju u otvorenom tekstu, izravni TLS i nadogradnju putem StartTLS-a, istodobne zahtjeve cijevi, ekskluzivne transakcije s automatskim vraćanjem putem `with_tx`, predmemoriju predkompiliranih upita fiksne veličine na temelju `@lru.Lru`, spajanje predkompilacija pri promašaju predmemorije u jednom povratnom putu, asinhroni kanali obavijesti `LISTEN` / `NOTIFY`, ograničeni skup veza (`Pool`) te prebacivanje pri neispravnosti i preusmjerene pokušaje povezivanja na više peer čvorova (`PeerClient` i `ReadOnly`).

## Primjer upotrebe

Uvesti u `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Povezati se na pojedinačni PostgreSQL putem niza za povezivanje i izvršiti istodobne upite i transakcije:

```moonbit
// Izgraditi konfiguraciju iz URI-ja i automatski zatvoriti putem with_client
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Istodobno ponovno korištenje cijevi i pogotke predmemorije predkompilacija unutar iste veze
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Ekskluzivna transakcija: ako funkcija baci pogrešku ili dođe do asinhronog otkazivanja, putem protect_from_cancel šalje se ROLLBACK
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Omogućiti visokodostupno usmjeravanje i ponavljanje samo za čitanje za više peer PostgreSQL čvorova:

```moonbit
// Podržava razrješenje niza veza s više čvorova odvojenih zarezima i preusmjerene pokušaje povezivanja
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() obuhvaća sučelje Executor; pri prekidu transporta prebacuje na drugi čvor i sigurno ponavlja
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Pisanje upita neće se nečujno ponovno izvršiti nakon prekida veze
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Dizajn optimizacije performansi

- Zajednički [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` s potpuno dvosmjernim spajanjem mikroserija (`auto_pipeline` je zadanom uključen; prilagodba ili isključivanje putem `auto_pipeline` i `auto_pipeline_limit`): istodobni zahtjevi na istoj vezi spajaju se u mikroserije za pisanje putem raspodjelnog sloja, a odgovori se u Leader-Follower čitačkim gorutinama vraćaju u ispravan redoslijed
- Izvanpojasno otkazivanje upita i promatranje: `Client` tijekom rukovanja bilježi `BackendKeyData`, može putem `cancel_query()` poslati `CancelRequest` za prekid sporih upita na poslužitelju, podržava `cancel_on_timeout` vremensko otkazivanje i `on_query` kuku za bilježenje trajanja SQL-a
- `COPY` strujanje uvoza i izvoza: putem ekskluzivnog kanala sinkrono podržava `copy_in` skupno pisanje i `copy_out` izlaz povratnim pozivom po okviru, uz ograničeni bazen veza `Pool` za izolaciju konkurentnih transakcija
- `@lru.Lru` predmemorija pripremljenih naredbi, dekodiranje binarnih stupaca rezultata i spajanje istovremenih identičnih zahtjeva: SQL istog oblika fragmentirano po OID-ovima parametara predmemorira ručke pripremljenih naredbi; pri prvom stvaranju tablice i ulasku u predmemoriju na temelju `@pg_proto.supports_binary_result` unaprijed izračunava `result_formats`, pri pogotku predmemorije tijekom izvršavanja za stupce s izvornom sposobnošću binarnog dekodiranja traži binarni format rezultata, dok za prilagođeni `type_map` ili stupce datuma i vremena zadržava tekstualni format; pri konkurentnom hladnom pokretanju istog SQL-a putem `@rt.Waiter` spaja zahtjeve za pripremu naredbi; pri izbacivanju iz predmemorije `Close(S)` poruku spaja u jedno putovanje nove naredbe
- Zaštita stanja transakcije: sprječava slanje golih `BEGIN`, `COMMIT`, `ROLLBACK` izvan `with_tx`; kada se unutar `with_tx` dogodi iznimka ili vanjsko otkazivanje `@rt.race`, u neotkazivom području šalje natrag `ROLLBACK`

## Opis sučelja

### Konfiguracija i samostalni klijent

- `Config::from_url(url)`: raščlanjivanje nizova veze `postgres://` / `postgresql://`, podržava `sslmode` (`prefer` / `allow` postavljaju `tls_optional`, pri odbijanju TLS-a na poslužitelju vraća se na čisti tekst; `require` / `verify-*` zahtijevaju TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` i `auto_pipeline`; `Config` dodatno podržava konfiguraciju `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` i `dialer`
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: struktura asinkrone obavijesti, sadrži `pid`, `channel`, `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: ograničeni asinkroni bazen veza temeljen na semaforu, podržava `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` i implementira `Executor`
- `Executor`, `Tx`, `QueryResult`, `Row`: implementer `Executora` mora samo pružiti `query` i `simple_query`, a `query_one` i `exec` imaju zadane implementacije temeljene na `query`u

### Visokodostupni peer klijenti i tipovi pogrešaka

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: putem `node : Config` ponovno se koristi predložak konfiguracije za jedan čvor, a kombinirano sa skupom peer čvorova te parametrima za odgodu i hedging, raspoređuje [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: implementira `Executor` za usmjeravanje samo za čitanje i pruža `query_scalar`, omogućujući logici skladišta prebacivanje na peer repliku za čitanje ili istu primarnu instancu
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; pruža metode `is_transport()` i `message()`

Kodiranje i dekodiranje temeljnog protokola vidjeti u [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Lokalno testiranje u kontejnerima

Direktorij sadrži testno okruženje s dva čvora PostgreSQLa koji koriste SCRAM-SHA-256, vidjeti [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Postavite `ANYDB_LIVE_DOCKER=1` i pokrenite `moon test --target native pg` za izvođenje integracijskih testova s krajem do kraja na stvarnoj bazi podataka.
