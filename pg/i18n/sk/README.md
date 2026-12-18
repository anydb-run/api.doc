# pg

Asynchrónny klient PostgreSQL napísaný výlučne v MoonBit. Na základe zdieľaných potrubí a transportnej vrstvy podporuje natívny cieľ aj cieľ Wasm-GC pre Cloudflare Workers `cloudflare:sockets`.

Podporuje autentifikáciu SCRAM-SHA-256 / MD5 / prostým textom, priame TLS aj upgrade cez StartTLS, súbežné požiadavky cez potrubia, exkluzívne transakcie s automatickým odrolovaním prostredníctvom `with_tx`, vyrovnávaciu pamäť vopred kompilovaných výrazov s pevnou kapacitou založenú na `@lru.Lru`, zlúčenie vopred kompilovaných výrazov pri meškaní vyrovnávacej pamäte v rámci jednej cesty tam a späť, asynchrónne komunikačné kanály `LISTEN` / `NOTIFY`, obmedzený pool pripojení (`Pool`) aj presmerovanie pri zlyhaní a vyrovnávanie vytvorenia pripojení medzi viacerými partnermi (`PeerClient` a `ReadOnly`).

## Príklad použitia

Importujte do `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Pripojte sa k samostatnej inštancii PostgreSQL pomocou reťazca pripojenia a vykonávajte súbežné dotazy a transakcie:

```moonbit
// Konfiguráciu vytvorte z URI a pomocou with_client automaticky zabezpečte jej uzavretie
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Na rovnakom pripojení využite súbežné zdieľanie potrubí a zásahy do vyrovnávacej pamäte vopred kompilovaných výrazov
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Exkluzívna transakcia: ak funkcia vyvolá chybu alebo dôjde k asynchrónnemu zrušeniu, protect_from_cancel odošle ROLLBACK
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Pre viaceré uzly PostgreSQL zapnite vysokú dostupnosť, smerovanie a opätovné skúšanie čitateľných operácií:

```moonbit
// Podporuje analýzu reťazca pripojenia s viacerými uzlami oddelenými čiarkami a vyrovnávanie vytvorenia pripojení
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() obaľuje rozhranie Executor; pri prerušení transportu prejde na záložný uzol a bezpečne operáciu zopakuje
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Po prerušení pripojenia počas zapisovacieho dotazu nedôjde k tichému opakovaniu
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Návrh optimalizácie výkonu

- Zdieľaný [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` spája mikrodávkovanie v oboch smeroch (`auto_pipeline` je predvolene zapnutý a možno ho upravovať alebo vypnúť pomocou `auto_pipeline` a `auto_pipeline_limit`): súbežné požiadavky na rovnakom pripojení sa po plánovaní zoskupia do mikrodávkových zápisov a odpovede sa v čitateľských gorutinách Leader–Follower zaradia do správneho poradia
- Zrušenie dotazu mimo hlavnej pracovnej vetvy a pozorovateľnosť: `Client` počas dohadovania pripojenia zaznamená `BackendKeyData` a pomocou `cancel_query()` môže odoslať `CancelRequest` na zastavenie pomalého dotazu na strane servera. Podporuje časované zrušenie cez `cancel_on_timeout` a háčik `on_query` na zaznamenanie času vykonania SQL
- Prúdený import a export cez `COPY`: exkluzívny kanál synchronizuje hromadný zápis `copy_in` a výstup s volaním späť pre každý rámec `copy_out`; spolu s obmedzeným poolom pripojení `Pool` izoluje súbežné transakcie
- Vyrovnávacia pamäť pripravených príkazov `@lru.Lru`, dekódovanie stĺpcov binárnych výsledkov a deduplikácia typu singleflight: popisovače pripravených príkazov pre SQL s rovnakým tvarom sa ukladajú do vyrovnávacej pamäte s oddielmi podľa OID parametrov; pri prvom vytvorení a uložení do vyrovnávacej pamäte sa na základe `@pg_proto.supports_binary_result` vopred vypočíta `result_formats`, pri vykonaní po zásahu do vyrovnávacej pamäte sa pre stĺpce s natívnou podporou binárneho dekódovania vyžiada binárny formát výsledku, zatiaľ čo pre stĺpce s vlastnou `type_map` alebo s dátumom a časom sa ponechá textový formát; pri súbežnom studenom štarte rovnakého SQL sa požiadavky na prípravu príkazu zlúčia pomocou `@rt.Waiter`; pri vyradení z vyrovnávacej pamäte sa správa `Close(S)` pripojí k novému príkazu v rámci jediného sieťového kolobehu
- Ochrana stavu transakcie: zabráni odoslaniu samostatných príkazov `BEGIN`, `COMMIT` a `ROLLBACK` mimo `with_tx`; ak vo vnútri `with_tx` dôjde k výnimke alebo k zrušeniu externým `@rt.race`, v sekcii, ktorú nemožno zrušiť, odošle `ROLLBACK`

## Popis rozhrania

### Konfigurácia a samostatný klient

- `Config::from_url(url)`: parsovanie pripojovacích reťazcov `postgres://` / `postgresql://` s podporou `sslmode` (`prefer` / `allow` nastavia `tls_optional` a ak server odmietne TLS, prejde sa na nešifrovaný prenos; `require` / `verify-*` vyžadujú TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` a `auto_pipeline`; `Config` navyše podporuje konfiguráciu `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` a `dialer`
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: štruktúra asynchrónneho oznámenia obsahujúca `pid`, `channel` a `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: obmedzený asynchrónny pool pripojení založený na semafore, podporuje `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()` a `close()` a implementuje `Executor`
- `Executor`, `Tx`, `QueryResult`, `Row`: Implementácia `Executor` musí poskytovať iba `query` a `simple_query`; `query_one` a `exec` majú predvolené implementácie založené na `query`

### Vysokodostupný peer klient a typy chýb

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: Pomocou `node : Config` sa opätovne využíva šablóna konfigurácie jedného uzla; spolu so zoznamom peer uzlov a parametrami backoff a hedging sa riadi modulom [peer](https://github.com/anydb-run/api/tree/main/peer).
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: Implementuje `Executor` pre čitateľnú cestu a poskytuje `query_scalar`, čo umožňuje logike úložiska prepínať medzi sekundárnymi peer uzlami alebo rovnakou hlavnou inštanciou.
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; poskytuje metódy `is_transport()` a `message()`.

Kódovanie a dekódovanie podkladového protokolu sú popísané v [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Lokálne testovanie v kontajneroch

Adresár obsahuje testovacie prostredie PostgreSQL s dvoma uzlami a mechanizmom SCRAM-SHA-256; pozri [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Nastavením `ANYDB_LIVE_DOCKER=1` a spustením `moon test --target native pg` vykonáte end-to-end integračné testy so skutočnou databázou.
