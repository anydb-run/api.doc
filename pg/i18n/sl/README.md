# pg

Asinhroni odjemalec PostgreSQL, povsem implementiran v MoonBit, ki na podlagi skupnih cevovodov in omrežne plasti podpira cilje Wasm-GC za Native in Cloudflare Workers `cloudflare:sockets`.

Podpira preverjanje pristnosti SCRAM-SHA-256 / MD5 / v prostem besedilu, neposredni TLS in nadgradnjo StartTLS, sočasne zahteve po cevovodih, samodejne povračne transakcije z ekskluzivnim `with_tx`, predpomnilnik predkompiliranih stavk z omejeno kapaciteto na osnovi `@lru.Lru`, združevanje predkompilacije ob prometu v predpomnilniku z enim prehodom, asinhroni kanali za obvestila `LISTEN` / `NOTIFY`, omejeno bazno povezav (`Pool`) ter preklapljanje ob odpovedi med več enakopravnimi odjemalci in vzpostavljanje povezav v nasprotnih smereh (`PeerClient` in `ReadOnly`).

## Primeri uporabe

Uvozite v `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Povežite se z enim samim PostgreSQL vozliščem prek niza za povezavo in izvedite sočasne poizvedbe ter transakcije:

```moonbit
// Konfiguracijo ustvarite prek URI-ja in z `with_client` samodejno upravljajte zapiranje
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Sočasna ponovna uporaba cevovoda in zadetki v predpomnilniku predkompiliranih poizvedb znotraj iste povezave
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Ekskluzivna transakcija: ob napaki v funkciji ali asinhronem preklicu prek `protect_from_cancel` pošlje `ROLLBACK`
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Za več enakovrednih vozlišč PostgreSQL omogočite usmerjanje s visoko razpoložljivostjo in ponovno izvedbo samo za branje:

```moonbit
// Podprta je razčlenitev nizov za povezavo z več vozlišči, ločenimi z vejico, ter vzpostavljanje povezav v zaobični poti
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // `read_only()` ovija vmesnik `Executor`; ob prekinitvi prenosa preklopi na odporno vozlišče in varno poskusi znova
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Pisalne poizvedbe se po prekinitvi povezave ne ponovijo v tišini
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Zasnova optimizacije zmogljivosti

- Deljeni [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` združuje zahtevke v mikrosklope polnopolne komunikacije (`auto_pipeline` je privzeto vklopljen, prilagajanje ali izklop pa omogočata `auto_pipeline` in `auto_pipeline_limit`): sočasni zahtevki na isti povezavi se po razporejanju zapišejo v mikrosklope, odgovori pa se v izvedenskih rutinah za branje vodja–podrejeni vrnejo v pravilnem zaporedju
- Preklic poizvedb zunaj glavnega toka in opazljivost: `Client` med stiskom roke zabeleži `BackendKeyData`, prek `cancel_query()` pa lahko pošlje `CancelRequest` in prekine počasne poizvedbe na strežniku. Podprta sta časovno določena preklic s `cancel_on_timeout` ter zabeleževanje časa izvedbe SQL-ja s kavlji `on_query`
- Vnos in izvoz podatkov s pretokom `COPY`: prek ekskluzivnega kanala sinhrono podpira množično vpisovanje s `copy_in` ter izpis po okvirih s povratnim klicem s `copy_out`, medtem ko omejen bazen povezav `Pool` izolira sočasne transakcije
- `@lru.Lru` predpomnilnik predkompiliranih izjav, dekodiranje stolpcev binarnih rezultatov in odpravljanje podvojkov: izjave SQL z enako strukturo se predkompilirani ročaji shranijo v predpomnilnik, razdeljene po OID-ju parametrov; ob prvem vnosu tabele v predpomnilnik se glede na `@pg_proto.supports_binary_result` vnaprej izračunajo `result_formats`, ob zadetku predpomnilnika pa se za stolpce z izvorno binarno dekodirano sposobnostjo zahteva binarna oblika rezultatov, medtem ko se za stolpce z lastnim `type_map` ali stolpce datumov in časa ohrani besedilna oblika; ob sočasnem hladnem zagonu iste izjave SQL se zahtevki za predkompilacijo združijo prek `@rt.Waiter`; ob izločitvi iz predpomnilnika se sporočila `Close(S)` združijo v eno samo potovanje tja in nazaj za novo izjavo
- Zaščita stanja transakcije: prepreči pošiljanje samostojnih `BEGIN`, `COMMIT`, `ROLLBACK` zunaj `with_tx`; ob izjemi znotraj `with_tx` ali preklicu s strani zunanjega `@rt.race` se v območju brez preklica pošlje `ROLLBACK`

## Opis vmesnika

### Konfiguracija in samostojni odjemalec

- `Config::from_url(url)`: razčlenjevanje povezavnih nizov `postgres://` / `postgresql://`, podpira `sslmode` (`prefer` / `allow` nastavi `tls_optional`, ob zavrnitvi TLS s strani strežnika se vrne na nešifrirano povezavo; `require` / `verify-*` zahtevata TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` in `auto_pipeline`; `Config` dodatno podpira nastavitve `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` in `dialer`
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: struktura za asinhrona obvestila, ki vsebuje `pid`, `channel` in `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: omejeno asinhrono skladišče povezav na podlagi semaforja, podpira `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` in implementira `Executor`
- `Executor`, `Tx`, `QueryResult`, `Row`: Implementatorji `Executor` zagotoviti morajo le `query` in `simple_query`; `query_one` in `exec` zagotavljata privzeto implementacijo na podlagi `query`

### Visoko razpoložljivi enakovredni odjemalci in vrste napak

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: Z uporabo `node : Config` se ponovno izkoristi predloga konfiguracije posameznega vozlišča ter jo združi s skupino enakovrednih vozlišč in parametri za odmik ter hedžiranje; usmerja jih [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: Implementira `Executor` za usmerjanje samo za branje in zagotavlja `query_scalar`, s čimer omogoča logiki skladiščenja preklop na enakovredno sekundarno vozlišče ali na isto primarno instanco
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; zagotavlja metodi `is_transport()` in `message()`

Kodiranje in dekodiranje temeljnega protokola glejte v [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Lokalno testiranje v vsebnikih

V imeniku je testno okolje PostgreSQL z dvema vozliščema in mehanizmom SCRAM-SHA-256; glejte [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Z nastavitvijo `ANYDB_LIVE_DOCKER=1` in zagonom `moon test --target native pg` lahko izvedete celovite end-to-end integracijske teste z resnično podatkovno bazo.
