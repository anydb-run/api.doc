# pg

Асинхрони PostgreSQL клијент искључиво реализован у MoonBit-у, заснован на дељеним цевоводима и слоју за пренос, са подршком за Native и Cloudflare Workers `cloudflare:sockets` Wasm-GC циљеве.

Подржава SCRAM-SHA-256 / MD5 / аутентификацију отвореним текстом, директни TLS и надоградњу StartTLS, упоредне захтеве преко цевовода, ексклузивне трансакције са аутоматским повлачењем преко `with_tx`, кеш претходно компајлираних инструкција фиксне капацитетности заснован на `@lru.Lru`, спајање претходно компајлираних упита при промашају кеша у једном проласку, асинхроне канале за обавештења преко `LISTEN` / `NOTIFY`, ограничени пул веза (`Pool`) као и пребацување при отказивању и хедџовање успостављања веза на више чворова (`PeerClient` и `ReadOnly`).

## Пример употребе

Увести у `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Повезати се са самосталним PostgreSQL сервером преко ниска за везу и извршити упоредне упите и трансакције:

```moonbit
// Конфигурација се гради преко URI-ја, а затварање се аутоматски управља помоћу with_client
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Упоредно поновно коришћење цевовода и погодак кеша претходно компајлираних упита у оквиру исте везе
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Ексклузивна трансакција: ако функција избаци грешку или дође до асинхроног отказивања, преко protect_from_cancel шаље се ROLLBACK
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Омогућити високу доступност и поновно покушавање за читање само код више PostgreSQL чворова:

```moonbit
// Подржава парсирање ниске за везу са више чворова издвојених зарезом и хедџовање успостављања веза
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() обавија Executor интерфејс; при
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Upiti za pisanje se ne ponavljaju tiho nakon prekida veze
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Dizajn optimizacije performansi

- Deljeni [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` sa full-duplex mikro-batch spajanjem (`auto_pipeline` je podrazumevano uključen, može se podešavati ili isključiti preko `auto_pipeline` i `auto_pipeline_limit`): konkurentni zahtevi na istoj vezi šalju se spajanjem mikro-batch upisa kroz scheduler slice, a odgovori se u Leader-Follower čitačkim korutinama vraćaju u redosledu sa žice
- Out-of-band otkazivanje upita i observabilnost: `Client` tokom rukovanja beleži `BackendKeyData`, može preko `cancel_query()` da pošalje `CancelRequest` i prekine spore upite na serveru, podržava `cancel_on_timeout` za otkazivanje po tajmeru i `on_query` hook za evidentiranje trajanja SQL upita
- `COPY` streaming uvoz/izvoz: preko ekskluzivnog kanala sinhrono podržava `copy_in` grupno upisivanje i `copy_out` izlaz po frejmu kroz callback, uz ograničen connection pool `Pool` za izolaciju konkurentnih transakcija
- `@lru.Lru` keš pripremljenih izjava, dekodiranje binarnih rezultata kolona i single-flight deduplikacija: SQL istog oblika kešira pripremljene ručke podeljene po OID-u parametara; prilikom prvog dodavanja u keš unapred se izračunava `result_formats` na osnovu `@pg_proto.supports_binary_result`, a pri izvršavanju iz keša za kolone sa sposobnošću nativnog binarnog dekodiranja traži se binarni format rezultata, dok se za prilagođeni `type_map` ili kolone datuma i vremena zadržava tekstualni format; pri konkurentnom hladnom startu istog SQL-a zahtevi za pripremu se spajaju preko `@rt.Waiter`; pri izbacivanju iz keša poruka `Close(S)` se spaja u jedno putovanje nove izjave
- Zaštita stanja transakcije: sprečava slanje sirovih `BEGIN`, `COMMIT`, `ROLLBACK` izvan `with_tx`; kada unutar `with_tx` dođe do izuzetka ili spoljašnjeg otkazivanja `@rt.race`, u neotkazivoj zoni se šalje nazad `ROLLBACK`

## Opis interfejsa

### Konfiguracija i samostalni klijent

- `Config::from_url(url)`: parsiranje connection stringa `postgres://` / `postgresql://`, podržava `sslmode` (`prefer` / `allow` postavljaju `tls_optional`, uz povratak na plaintext kada server odbije TLS; `require` / `verify-*` zahtevaju TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` i `auto_pipeline`; `Config` dodatno podržava `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` i konfiguraciju `dialer`
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: struktura asinhronog obaveštenja, sadrži `pid`, `channel`, `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: ograničen asinhroni connection pool zasnovan na semaforu, podržava `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` i implementira `Executor`
- `Executor`, `Tx`, `QueryResult`, `Row`: Implementer `Executor`-a treba da obezbedi samo `query` i `simple_query`, dok `query_one` i `exec` imaju podrazumevanu implementaciju zasnovanu na `query`-u

### Visokodostupni peer-klijenti i tipovi grešaka

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: Reupotrebljava šablon konfiguracije jednog čvora preko `node : Config` i, u kombinaciji sa skupom peer-čvorova i parametrima za odgađanje i kompenzaciju, raspoređuje ga [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: Implementira `Executor` za samo-čitljivo rutiranje i obezbeđuje `query_scalar`, čime logici skladišta omogućava prebacivanje na peer-slave čvor ili istu glavnu instancu
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; obezbeđuje metode `is_transport()` i `message()`

Za enkodovanje i dekodiranje protokola nižeg nivoa pogledajte [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Lokalno testiranje u kontejnerima

Direktorijum sadrži testno okruženje sa dva PostgreSQL čvora sa SCRAM-SHA-256; pogledajte [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Postavite `ANYDB_LIVE_DOCKER=1` i pokrenite `moon test --target native pg` da biste izvršili integraciona testiranja kraja do kraja sa stvarnom bazom podataka.
