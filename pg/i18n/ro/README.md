# pg

Client PostgreSQL asincron implementat pur în MoonBit, bazat pe conducte partajate și care, la nivel de transport, suportă Native și ținta Wasm-GC `cloudflare:sockets` pentru Cloudflare Workers.

Suportă autentificare SCRAM-SHA-256 / MD5 / în text clar, TLS direct și upgrade StartTLS, cereri concurente pe conducte, tranzacții exclusive cu rollback automat prin `with_tx`, un cache de instrucțiuni precompilate cu capacitate fixă bazat pe `@lru.Lru`, fuzionarea cererilor de instrucțiuni precompilate ne-găsite în cache într-un singur dus-întors, canale asincrone de notificare `LISTEN` / `NOTIFY`, un pool de conexiuni cu limită (`Pool`), precum și failover multi-peer și stabilirea de conexiuni de tip hedging (`PeerClient` și `ReadOnly`).

## Exemplu de utilizare

Importați în `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Conectați-vă la un server PostgreSQL standalone printr-un șir de conexiune și executați interogări și tranzacții concurente:

```moonbit
// Construiți configurația dintr-un URI și utilizați with_client pentru închiderea automată
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Reutilizarea concurentă a conductelor pe aceeași conexiune și găsiri în cache-ul de instrucțiuni precompilate
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Tranzacție exclusivă: dacă funcția aruncă o eroare sau este anulată asincron, trimite ROLLBACK prin protect_from_cancel
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Activați rutarea de înaltă disponibilitate și reîncercarea pentru operațiuni read-only pentru noduri PostgreSQL multi-peer:

```moonbit
// Analizează șiruri de conexiune cu mai multe noduri separate prin virgulă și stabilește conexiuni de tip hedging
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() încapsulează interfața Executor și, în caz de deconectare, face failover și reîncearcă în siguranță
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Interogările de scriere nu sunt retransmise silențios după o deconectare
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Design pentru optimizarea performanței

- Fuziunea în micro-loturi full-duplex a [conn](https://github.com/anydb-run/api/tree/main/conn) partajate prin `Pipeline` (`auto_pipeline` este activat implicit și poate fi ajustat sau dezactivat prin `auto_pipeline` și `auto_pipeline_limit`): cererile concurente de pe aceeași conexiune sunt programate, scrise în micro-loturi și trimise, iar răspunsurile sunt așezate în ordine secvențială în corutinele de citire Leader-Follower.
- Anularea interogărilor out-of-band și observabilitate: `Client` înregistrează `BackendKeyData` în timpul fazei de handshake și poate trimite un `CancelRequest` prin `cancel_query()` pentru a întrerupe interogările lente de pe server; suportă anularea programată prin `cancel_on_timeout` și înregistrarea duratei SQL prin hook-ul `on_query`.
- Importuri și exporturi prin streaming cu `COPY`: suportă scrieri în lot prin `copy_in` și ieșiri prin callback-uri cadru cu cadru prin `copy_out`, sincronizate printr-un canal exclusiv și izolate de tranzacțiile concurente cu ajutorul pool-ului de conexiuni cu limită `Pool`.
- Cache de instrucțiuni precompilate `@lru.Lru`, decodarea coloanelor de rezultate în format binar și deduplicare într-un singur dus-întors: instrucțiunile SQL cu aceeași structură sunt fragmentate în cache după OID-urile parametrilor pentru a stoca handle-urile precompilate; la prima creare a unui tabel în cache, `result_formats` este calculat în prealabil pe baza `@pg_proto.supports_binary_result`; la o găsire în cache, pentru coloanele care pot fi decodate nativ în format binar se solicită formatul binar, în timp ce pentru `type_map` personalizate sau coloanele de dată și oră se păstrează formatul text; la pornirea la rece a aceleiași interogări concurente, cererile de precompilare sunt fuzionate prin `@rt.Waiter`; la expirarea din cache, mesajele `Close(S)` sunt fuzionate într-un singur dus-întors pentru noua instrucțiune.
- Protecția stării tranzacției: interzice trimiterea directă a `BEGIN`, `COMMIT` sau `ROLLBACK` în afara `with_tx`; dacă apare o excepție în interiorul `with_tx` sau o anulare externă prin `@rt.race`, trimite `ROLLBACK` în secțiunea neanulabilă.

## Descrierea interfețelor

### Configurație și client pentru un singur nod

- `Config::from_url(url)`: analizează șiruri de conexiune `postgres://` / `postgresql://` și suportă `sslmode` (`prefer` / `allow` setează `tls_optional` și revine la text clar dacă serverul refuză TLS; `require` / `verify-*` impun TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` și `auto_pipeline`; `Config` suportă, de asemenea, `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` și configurația `dialer`.
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`.
- `Notification`: structură pentru notificări asincrone, care conține `pid`, `channel` și `payload`.
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: pool de conexiuni asincrone cu limită, bazat pe semafoare, care suportă `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` și implementează `Executor`.
- `Executor`, `Tx`, `QueryResult`, `Row`: Implementatorul `Executor` trebuie să furnizeze doar `query` și `simple_query`; `query_one` și `exec` beneficiază de implementări implicite bazate pe `query`

### Clienți egali de înaltă disponibilitate și tipuri de erori

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: Reutilizează șablonul de configurare pentru un singur nod prin `node : Config` și, combinat cu mulțimea de noduri egale și parametrii de evitarea și compensare, este planificat de [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: Implementează `Executor` pentru rutarea doar-citire și oferă `query_scalar`, permițând logicii de depozit să comute între noduri secundare egale sau aceeași instanță primară
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; oferă metodele `is_transport()` și `message()`

Codificarea și decodificarea protocoalelor de nivel inferior sunt descrise în [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Testare locală în containere

Directorul conține un mediu de testare PostgreSQL SCRAM-SHA-256 cu două noduri; consultați [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Setarea `ANYDB_LIVE_DOCKER=1` și rularea `moon test --target native pg` execută teste de integrare end-to-end cu baze de date reale.
