# pg

Asinhronais PostgreSQL klients, kas pilnībā implementēts valodā MoonBit un, balstoties uz koplietotu konveijeru un transporta slāni, atbalsta Native un Cloudflare Workers `cloudflare:sockets` Wasm-GC mērķus.

Atbalsta SCRAM-SHA-256 / MD5 / atvērta teksta autentifikāciju, Direct TLS un StartTLS jaunināšanu, vienlaicīgus konveijera pieprasījumus, `with_tx` ekskluzīvas transakcijas ar automātisku atcelšanu, fiksētas ietilpības iepriekš sagatavoto izteikumu kešatmiņu, kuras pamatā ir `@lru.Lru`, vienā saziņas ciklā apvienotu sagatavošanu kešatmiņas netrāpījuma gadījumā, `LISTEN` / `NOTIFY` asinhronos paziņojumu kanālus, ierobežota apjoma savienojumu kopu (`Pool`), kā arī automātisku pārslēgšanos starp vairākiem vienaudžiem un dublējošu savienojumu izveidi (`PeerClient` un `ReadOnly`).

## Lietošanas piemēri

Iekļaujiet `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Izveidojiet savienojumu ar atsevišķu PostgreSQL instanci, izmantojot savienojuma virkni, un izpildiet vienlaicīgus vaicājumus un transakcijas:

```moonbit
// Izveidojiet konfigurāciju no URI un izmantojiet with_client, lai automātiski pārvaldītu aizvēršanu
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Vienlaicīga konveijera koplietošana un iepriekš sagatavoto izteikumu kešatmiņas trāpījumi vienā savienojumā
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Ekskluzīva transakcija: ja funkcija izmet izņēmumu vai notiek asinhrona atcelšana, ROLLBACK tiek nosūtīts, izmantojot protect_from_cancel
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Iespējojiet augstas pieejamības maršrutēšanu un tikai lasīšanas operāciju atkārtotu izpildi vairāku vienaudžu PostgreSQL mezglu vidē:

```moonbit
// Atbalsta vairāku mezglu savienojuma virkņu, kurās mezgli atdalīti ar komatiem, parsēšanu un dublējošu savienojumu izveidi
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() iesaiņo Executor saskarni; transporta savienojuma pārrāvuma gadījumā tā pārslēdzas uz citu mezglu un droši atkārto mēģinājumu
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Rakstīšanas vaicājumi pēc savienojuma pārrāvuma netiek klusi atkārtoti izpildīti
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Veiktspjas optimizācijas arhitektūra

- Kopīgais [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` piln_duplexa mikrobāžu apvienošana (`auto_pipeline` ieslēgts pēc noklusējuma, regulējams vai atceļams ar `auto_pipeline` un `auto_pipeline_limit`): paralēlie pieprasījumi vienā savienojumā tiek apvienoti plānošanas mikrobāžu rakstīšanā un nosūtīti kopā, atbilques Leader-Follower lasīšanas korektos tiek novietotas savā kabeļa secībā
- Izsekluāra jautājumu atcelšana un novērojamība: `Client` rokasdzīšanas posmā reģistrē `BackendKeyData`, ar `cancel_query()` var nosūtīt `CancelRequest`, lai pārtrauktu lēnos servera jautājumus, atbalsta `cancel_on_timeout` laika balstītu atcelšanu un `on_query` āķa SQL izpildes laika reģistrēšanu
- `COPY` straumes formāta importa un eksporta: ar ekskluzīvu kanāla sinhronizāciju atbalsta `copy_in` daļveida rakstīšanu un `copy_out` kadrēta atpakaļsauces izvadi, kopā ar robežotu `Pool` izolē paralēlās transaksijas
- `@lru.Lru` iepriekš kompilētu teikumu kešu, binārā rezultātu kolonu dekodēšana un vienkārša de-duplikācija: identisks SQL tiek kešots pēc parametru OID fragmentiem; pirmo reizi, kad teikums tiek ievietots kešā, saskaņā ar `@pg_proto.supports_binary_result` tiek iepriekš aprēķināta `result_formats`, keša trāpījuma izpildes laikā kolonām ar iebūvētu bināro dekodēšanu tiek pieprasīts binārā rezultāta formāts, savukārt pielāgotām `type_map` vai datuma/laika kolonām tiek saglabāts teksta formāts; paralēla auklā sākumā ar vienādu SQL `@rt.Waiter` apvieno iepriekš kompilēšanas pieprasījumus; keša izraidēšanas laikā `Close(S)` ziņa tiek apvienota jaunā teikumā vienā atpakaļgaitas ceļā
- Transaksijas stāvokļa aizsardzība: novērš `BEGIN`, `COMMIT`, `ROLLBACK` nosūtīšanu ārpus `with_tx`; ja `with_tx` iekšienē notiek izņēmums vai ārējais `@rt.race` atceļ, neatceļamajā zonā tiek izsūtīts `ROLLBACK`

## Interfeisa apraksts

### Konfigurācija un autonoms klients

- `Config::from_url(url)`: `postgres://` / `postgresql://` savienojuma virknes parsēšana, atbalsta `sslmode` (`prefer` / `allow` iestata `tls_optional`, ja serveris noraida TLS, atgriežas pie vienkārša teksta; `require` / `verify-*` prasa TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` un `auto_pipeline`; `Config` papildus atbalsta `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` un `dialer` konfigurāciju
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: asinhronā paziņojuma struktūra, satur `pid`, `channel`, `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: uz semaforu balstīts ierobežots asinhronais savienojumu baseins, atbalsta `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` un realizē `Executor`
- `Executor`, `Tx`, `QueryResult`, `Row`: `Executor` implementētājam jānodrošina tikai `query` un `simple_query`; `query_one` un `exec` pēc noklusējuma tiek īstenoti, balstoties uz `query`

### Augsti pieejami līdzvērtīgi klienti un kļūdu veidi

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: izmantojot `node : Config`, tiek atkārtoti izmantots viena mezgla konfigurācijas šablons, un, apvienojot to ar līdzvērtīgo mezglu kopu un atkāpšanās un riska seguma parametriem, to koordinē [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: īsteno `Executor` tikai lasāmajam maršrutam un nodrošina `query_scalar`, lai noliktavas loģika varētu pārslēgties uz līdzvērtīgo sekundāro mezglu vai to pašu galveno instanci
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; nodrošina metodes `is_transport()` un `message()`

Zemākā līmeņa protokola kodēšanu un dekodēšanu skatiet [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Vietējā konteinera testi

Mapē ietilpst divu mezglu PostgreSQL SCRAM-SHA-256 testa vide; skatiet [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Iestatiet `ANYDB_LIVE_DOCKER=1` un izpildiet `moon test --target native pg`, lai palaistu reālas datubāzes galu galu integrācijas testu.
