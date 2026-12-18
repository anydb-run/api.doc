# pg

Asynchronní klient PostgreSQL implementovaný čistě v MoonBitu, založený na sdíleném potrubí a transportní vrstvě, podporující nativní cíl i cíl Wasm-GC `cloudflare:sockets` pro Cloudflare Workers.

Podporuje ověřování SCRAM-SHA-256 / MD5 / prostým textem, přímé TLS i upgrade StartTLS, souběžné požadavky přes potrubí, exkluzivní transakce s automatickým odvoláním `with_tx`, cache předkompilovaných dotazů s pevnou kapacitou založenou na `@lru.Lru`, slučování předkompilací při zásahu mimo cache v jediné cestě tam a zpět, asynchronní kanál oznámení `LISTEN` / `NOTIFY`, omezený pool spojení (`Pool`) a přepínání při selhání mezi více peer uzly i vyrovnávací navazování spojení (`PeerClient` a `ReadOnly`).

## Příklady použití

Importujte do `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Připojte se k samostatnému PostgreSQL pomocí řetězce spojení a provádějte souběžné dotazy a transakce:

```moonbit
// Sestavte konfiguraci z URI a automaticky ji spravujte a uzavřete pomocí with_client
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Souběžné sdílení potrubí a zásahy do cache předkompilovaných dotazů v rámci jednoho spojení
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Exkluzivní transakce: pokud funkce vyvolá chybu nebo dojde k asynchronnímu zrušení, protect_from_cancel odešle ROLLBACK
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Pro více peer uzlů PostgreSQL zapněte vysoce dostupné směrování a opakování čtení:

```moonbit
// Podporuje rozbor řetězce spojení s více uzly oddělenými čárkami a vyrovnávací navazování spojení
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() obaluje rozhraní Executor, při přerušení transportu přepne na záložní uzel a bezpečně dotaz opakuje
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Po přerušení spojení u zápisového dotazu nedojde k tichému opětovnému odeslání
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Návrh optimalizace výkonu

- Sdílený [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` slučuje mikrodávky v obou směrech (`auto_pipeline` je výchozně zapnutý a lze jej upravit nebo vypnout pomocí `auto_pipeline` a `auto_pipeline_limit`): souběžné požadavky na stejném spojení se po seřazení v rámci plánovacího cyklu odesílají sloučené do mikrodávek a odpovědi se ve čtecích koutinech Leader-Follower přiřazují zpět podle pořadí na lince
- Mimosměrné rušení dotazů a pozorovatelnost: `Client` během navazování spojení zaznamenává `BackendKeyData` a pomocí `cancel_query()` může odeslat `CancelRequest` a přerušit pomalý dotaz na serveru, podporuje časované rušení pomocí `cancel_on_timeout` a hook `on_query` pro zaznamenávání doby trvání SQL
- Streamový import a export `COPY`: prostřednictvím exkluzivního kanálu synchronně podporuje hromadný zápis `copy_in` a výstup s voláním zpětně pro každý rámec `copy_out`, ve spolupráci s omezeným poolem spojení `Pool` izoluje souběžné transakce
- Cache předkompilovaných dotazů `@lru.Lru`, dekódování binárních sloupců výsledků a sloučení do jediného letu: předkompilované descriptory se pro SQL se stejnou strukturou ukládají do cache po fragmentech podle OIDů parametrů; při prvním vytvoření tabulky a vložení do cache se na základě `@pg_proto.supports_binary_result` předem vypočítají `result_formats`; při zásahu do cache se pro sloupce s nativní schopností binárního dekódování požaduje binární formát výsledku, zatímco pro vlastní `type_map` či sloupce data a času se zachovává textový formát; při souběžném studeném spuštění stejného SQL se požadavky na předkompilaci sloučí pomocí `@rt.Waiter`; při vyřazení z cache se zprávy `Close(S)` sloučí do jediné cesty tam a zpět nového dotazu
- Ochrana stavu transakce: brání odesílání samostatných `BEGIN`, `COMMIT`, `ROLLBACK` mimo `with_tx`; pokud uvnitř `with_tx` dojde k výjimce nebo k externímu zrušení prostřednictvím `@rt.race`, odešle se v nezrušitelné oblasti příkaz `ROLLBACK`

## Popis rozhraní

### Konfigurace a klient pro samostatný uzel

- `Config::from_url(url)`: rozbor řetězců spojení `postgres://` / `postgresql://`, podporuje `sslmode` (`prefer` / `allow` nastavuje `tls_optional`, při odmítnutí TLS serverem přejde na prostý text; `require` / `verify-*` vyžaduje TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` a `auto_pipeline`; `Config` navíc podporuje `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` a konfiguraci `dialer`
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: struktura asynchronního oznámení obsahující `pid`, `channel`, `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: omezený asynchronní pool spojení založený na semaforu, podporuje `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` a implementuje `Executor`
- `Executor`, `Tx`, `QueryResult`, `Row`: Implementace `Executor` musí poskytovat pouze `query` a `simple_query`; `query_one` a `exec` mají výchozí implementaci založenou na `query`

### Vysoce dostupní peer klienti a typy chyb

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: Pomocí `node : Config` lze znovu použít šablonu konfigurace jednoho uzlu a kombinovat ji se sadou peer uzlů a parametry backoffu a hedgingu, které řídí modul [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: Implementuje `Executor` pro směrování pouze pro čtení a poskytuje `query_scalar`, což umožňuje logice úložiště přepínat na peer slave uzly nebo na stejnou master instanci
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; poskytuje metody `is_transport()` a `message()`

Kódování a dekódování protokolu nižší úrovně najdete v [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Lokální testování v kontejnerech

Adresář obsahuje testovací prostředí PostgreSQL se dvěma uzly a SCRAM-SHA-256; viz [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Nastavte `ANYDB_LIVE_DOCKER=1` a spusťte `moon test --target native pg` pro provedení end-to-end integračních testů se skutečnou databází.
