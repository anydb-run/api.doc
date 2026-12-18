# pg

Asinchroninis PostgreSQL klientas, visiškai įgyvendintas MoonBit, remiantis bendru vamzdynu ir transporto sluoksniu, palaikantis Native ir Cloudflare Workers `cloudflare:sockets` Wasm-GC tikslus.

Palaiko SCRAM-SHA-256 / MD5 / paprastojo teksto autentifikavimą, Direct TLS ir StartTLS atnaujinimą, lygiagrečias vamzdyno užklausas, `with_tx` išskirtines automatinio atšaukimo transakcijas, fiksuoto dydžio iš anksto paruoštų teiginių talpyklą, pagrįstą `@lru.Lru`, vieno kelio talpyklos nepataikymo iš anksto paruošto teiginio sujungimą, `LISTEN` / `NOTIFY` asinchroninius pranešimų kanalus, riboto dydžio jungčių telkinį (`Pool`) bei kelių partnerių perjungimą esant gedimui ir „hedged“ jungčių užmezgimą (`PeerClient` ir `ReadOnly`).

## Naudojimo pavyzdys

Įtraukite į `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Prisijunkite prie vieno PostgreSQL serverio naudodami prisijungimo eilutę ir vykdykite lygiagrečias užklausas bei transakcijas:

```moonbit
// Sukurkite konfigūraciją iš URI ir naudokite with_client automatiškai valdomam uždarymui
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Lygiagretus vamzdyno naudojimas toje pačioje jungtyje ir išankstinio parengimo talpyklos pataikymas
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Išskirtinė transakcija: funkcijai išmetus klaidą arba susidūrus su asinchroniniu atšaukimu, per protect_from_cancel siunčiamas ROLLBACK
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Kelių partnerių PostgreSQL mazgams įjunkite aukšto prieinamumo maršrutizavimą ir tik skaitymo pakartojimus:

```moonbit
// Palaikomas kableliais atskirtų kelių mazgų prisijungimo eilutės analizavimas ir „hedged“ jungčių užmezgimas
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() apgaubia Executor sąsają; nutrūkus transportui atliekamas perjungimas esant gedimui ir saugus pakartojimas
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Rašymo užklausos po ryšio nutrūkimo nebus tyliai kartojamos
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Veiksnėties optimizavimo projektas

- Bendrinamas [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` dviejų kryptimi mikrobatchio derinimas (`auto_pipeline` įjungtas pagal nutylėjimą, galima reguliuoti arba išjungti per `auto_pipeline` ir `auto_pipeline_limit`): to paties ryšio lygiagretūs užklausai per planuotojo mikrobatchių rašymus sujungiami ir išsiunčiami, o atsakymai Leader-Follower skaitymo koreutinuose išdėstomi pagal eilės tvarką
- Be pagrindinio kanalo užklausų nutraukimas ir stebimumas: `Client` rankos paspaudimo etape užrašo `BackendKeyData`, per `cancel_query()` gali išsiųsti `CancelRequest`, kad nutrauktų lėtas serverio užklausas, palaiko `cancel_on_timeout` laiko limituotą nutraukimą ir `on_query` kabliuką SQL trunkamumui užfiksuoti
- `COPY` srautinė įkėla ir išėmimas: per išskirtinį kanalą sinchronizuojamas `copy_in` grupinių rašymų ir `copy_out` kadro po kadro atgalinio ryšio išėjimo palaikymas, kartu su ribota ryšių grupė `Pool` izoliuojant lygiagretias transakcijas
- `@lru.Lru` iš anksto kompiliuotų kalbos teisių talpykla, dvienarių rezultatų stulpčių dekodavimas ir dvigubo paleidimo panaikinimas: to paties formos SQL pagal parametrų OID segmentus saugomos iš anksto sukompiliuotos žymės; pirmą kartą įtraukiant į talpyklą, pagal `@pg_proto.supports_binary_result` iš anksto apskaičiuojami `result_formats`, talpyklos pataikymo vykdymui stulpčiams, turintiems natūralų dvienario dekodavimo pajėgumą, reikalaujamas dvienarų rezultatų formatas, o savarankiškai sukonfiguruotiems `type_map` ar datos laiko stulpčiams išlaikomas tekstinis formatas; lygiagrečiams šaltų startų su ta pačia SQL per `@rt.Waiter` sujungiami iš anksto kompiliavimo užklausai; talpyklos išvalymo metu `Close(S)` žinutės sujungiamos į naujos kalbos teisių vieną kelio
- Transakcijos būsenos apsauga: neleidžiama už `with_tx` ribų išsiųsti nuogų `BEGIN`, `COMMIT`, `ROLLBACK`; kai `with_tx` viduje įvyksta išimtis arba išorinis `@rt.race` nutraukimas, negalimo nutraukti zonoje grąžinamas `ROLLBACK`

## Sąsajos aprašymas

### Konfigūravimas ir atskiras klientas

- `Config::from_url(url)`: `postgres://` / `postgresql://` ryšio eilutės analizė, palaiko `sslmode` (`prefer` / `allow` nustato `tls_optional`, kai serveris atmeta TLS, grįžtama į plokščiąją; `require` / `verify-*` reikalauja TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` ir `auto_pipeline`; `Config` papildomai palaiko `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` ir `dialer` konfigūravimą
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: asinchroninis pranešimo struktūros laukas, apima `pid`, `channel`, `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: semforu pagrįsta ribota asinchroninė ryšių grupė, palaiko `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` ir įgyvendina `Executor`
- `Executor`, `Tx`, `QueryResult`, `Row`: `Executor` įgyvendintojui tereikia pateikti `query` ir `simple_query`, o `query_one` ir `exec` pagal `query` suteikia numatytąsias implementacijas

### Aukšto prieinamumo lygiaverčiai klientai ir klaidų tipai

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: naudojant `node : Config` pakartotinai panaudojamas vieno mazgo konfigūracijos šablonas, o kartu su lygiaverčių mazgų rinkiniu bei atidėjimo ir konfliktų valdymo parametrais jį koordinuoja [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: įgyvendina `Executor` tik skaitymo maršrutams ir suteikia `query_scalar`, kad sandėlio logika galėtų persijungti į lygiaverčius skaitymo mazgus arba tą pačią pagrindinę instanciją
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; pateikia metodus `is_transport()` ir `message()`

Žemesnio lygio protokolo kodavimą ir dekodavimą aprašyta [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Vietinis testavimas konteineriuose

Kataloge yra dviejų mazgų PostgreSQL SCRAM-SHA-256 testavimo aplinka; žr. [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Nustatę `ANYDB_LIVE_DOCKER=1` ir paleidę `moon test --target native pg`, galėsite atlikti tikrų duomenų bazių galas į galą integracinį testą.
