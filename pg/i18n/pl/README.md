# pg

Asynchroniczny klient PostgreSQL zaimplementowany w czystym MoonBit, oparty na współdzielonym potoku i warstwie transportowej, obsługujący natywne środowiska oraz cel Wasm-GC dla `cloudflare:sockets` w Cloudflare Workers.

Obsługuje uwierzytelnianie SCRAM-SHA-256 / MD5 / tekstem jawnym, bezpośrednie TLS i aktualizację do StartTLS, współbieżne żądania potokowe, transakcje z automatycznym wycofaniem w trybie wyłącznym za pomocą `with_tx`, buforowanie prekompilowanych instrukcji o stałej pojemności oparte na `@lru.Lru`, łączenie prekompilacji w przypadku nieprzetłumaczenia do bufora w ramach pojedynczej podróży w obie strony, asynchroniczne kanały powiadomień `LISTEN` / `NOTIFY`, ograniczoną pulę połączeń (`Pool`) oraz przełączanie awaryjne i równoległe nawiązywanie połączeń dla wielu węzłów (`PeerClient` i `ReadOnly`).

## Przykłady użycia

Importuj w `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Połącz się z pojedynczym serwerem PostgreSQL za pomocą ciągu połączeń i wykonuj współbieżne zapytania oraz transakcje:

```moonbit
// Zbuduj konfigurację z URI i automatycznie zarządzaj zamykaniem za pomocą with_client
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Współbieżne ponowne wykorzystanie potoku i trafienia do bufora prekompilacji w ramach tego samego połączenia
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Transakcja wyłączna: w przypadku błędu w funkcji lub asynchronicznego anulowania funkcja protect_from_cancel wysyła ROLLBACK
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Włącz routowanie wysokiej dostępności i ponawianie operacji tylko do odczytu dla wielu węzłów PostgreSQL:

```moonbit
// Obsługuje parsowanie wielu węzłów oddzielonych przecinkami oraz równoległe nawiązywanie połączeń
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() opakowuje interfejs Executor, przełączając awaryjnie i bezpiecznie ponawiając operacje w przypadku rozłączenia transportu
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Zapytania zapisu nie są cicho ponawiane po rozłączeniu
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Projekt optymalizacji wydajności

- Współdzielony [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` łączy mikropartie w trybie pełnego dupleksu (`auto_pipeline` jest domyślnie włączone; można je dostosować lub wyłączyć za pomocą `auto_pipeline` i `auto_pipeline_limit`): współbieżne żądania na tym samym połączeniu są grupowane w mikropartie i wysyłane po zaplanowaniu, a odpowiedzi są przywracane w kolejności liniowej w korytach odczytu Leader-Follower
- Anulowanie zapytań poza głównym strumieniem i obserwowalność: `Client` podczas uzgadniania zapisuje `BackendKeyData`, co pozwala za pomocą `cancel_query()` wysłać `CancelRequest` i przerwać powolne zapytanie po stronie serwera; obsługiwane jest anulowanie okresowe przez `cancel_on_timeout` oraz hook `on_query` do rejestrowania czasu wykonania SQL
- `COPY` – strumieniowy import i eksport: przez dedykowany kanał synchronizacji obsługuje masowe zapisy `copy_in` oraz wyjście w formie wywołań zwrotnych dla każdego bloku `copy_out`, a w połączeniu z ograniczoną pulą połączeń `Pool` izoluje współbieżne transakcje
- `@lru.Lru` – buforowanie instrukcji wstępnie kompilowanych, dekodowanie binarnych kolumn wyników i deduplikacja pojedynczych zapytań: zapytania SQL o identycznej strukturze są fragmentowane i buforowane według OID parametrów; przy pierwszym dodaniu tabeli do bufora, na podstawie `@pg_proto.supports_binary_result` wstępnie obliczane są `result_formats`, a przy trafieniu do bufora podczas wykonania – dla kolumn z natywnym dekodowaniem binarnym żądany jest format binarny wyników, natomiast dla niestandardowych `type_map` lub kolumn daty i czasu zachowywany jest format tekstowy; przy współbieżnym „zimnym starcie" tego samego SQL zapytania wstępnie kompilowane są łączone za pomocą `@rt.Waiter`; przy eliminacji z bufora komunikaty `Close(S)` są łączone w pojedynczy cykl w obie strony dla nowej instrukcji
- Ochrona stanu transakcji: uniemożliwia wysyłanie surowych poleceń `BEGIN`, `COMMIT`, `ROLLBACK` poza `with_tx`; w przypadku wyjątku wewnątrz `with_tx` lub anulowania przez zewnętrzny `@rt.race`, w sekcji nieanulowalnej wysyłany jest `ROLLBACK`

## Opis interfejsu

### Konfiguracja i klient jednomaszynowy

- `Config::from_url(url)`: parsowanie ciągów połączeń `postgres://` / `postgresql://`, obsługa `sslmode` (`prefer` / `allow` ustawia `tls_optional` – gdy serwer odrzuci TLS, następuje cofnięcie do połączenia w tekście jawnym; `require` / `verify-*` wymaga TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` i `auto_pipeline`; `Config` dodatkowo obsługuje konfiguracje `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` i `dialer`
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: struktura asynchronicznych powiadomień, zawierająca `pid`, `channel`, `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: ograniczona asynchroniczna pula połączeń oparta na semaforach, obsługująca `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` oraz implementująca `Executor`
- `Executor`, `Tx`, `QueryResult`, `Row`: implementacja `Executor` wymaga jedynie dostarczenia `query` i `simple_query`; `query_one` oraz `exec` zapewniają domyślne implementacje oparte na `query`

### Wysokodostępni klienci peer-to-peer i typy błędów

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: przez `node : Config` ponownie wykorzystuje szablon konfiguracji pojedynczego węzła, łącząc go z kolekcją węzłów peer oraz parametrami backoff i hedgingiem, z zarządzaniem przez [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: implementuje `Executor` dla routingu tylko do odczytu i udostępnia `query_scalar`, umożliwiając logice warstwy repozytorium przełączanie się na węzły podrzędne peer lub tę samą instancję główną
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; udostępnia metody `is_transport()` i `message()`

Kodowanie i dekodowanie protokołu niskiego poziomu — patrz [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Testy w lokalnych kontenerach

Katalog zawiera środowisko testowe PostgreSQL z dwoma węzłami i uwierzytelnianiem SCRAM-SHA-256; patrz [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Ustaw `ANYDB_LIVE_DOCKER=1` i uruchom `moon test --target native pg`, aby wykonać testy integracyjne end-to-end na rzeczywistej bazie danych.
