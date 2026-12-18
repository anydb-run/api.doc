# pg

Puhas MoonBit teostus asünkroonsele PostgreSQL kliendile, mis põhineb jagatud torujuhtmel ja transpordikihil ning toetab Native ja Cloudflare Workers `cloudflare:sockets` Wasm-GC sihtmärke.

Toetab SCRAM-SHA-256 / MD5 / avateksti autentimist, Direct TLS ja StartTLS uuendamist, paralleelseid torujuhtme päringuid, `with_tx` eksklusiivset automaatse tagasivõtmisega tehingut, `@lru.Lru`-põhist fikseeritud mahuga eelkompileeritud lausete vahemälu, ühe edasi-tagasi käigu vahemälu tabamuse puudumisel eelkompileerimise ühendamist, `LISTEN` / `NOTIFY` asünkroonse teavituse kanalit, piiratud ühenduste basseini (`Pool`) ning mitme võrdväärse sõlme tõrke ülevõtmist ja paralleelset ühenduse loomist (`PeerClient` ja `ReadOnly`).

## Kasutusnäide

Lisa `moon.pkg`-sse:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Ühenda ühe masina PostgreSQL-iga ühendusstringi kaudu ning käivita paralleelsed päringud ja tehingud:

```moonbit
// Koosta konfiguratsioon URI kaudu ja kasuta with_client'i automaatse sulgemise haldamiseks
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Sama ühenduse sees paralleelne torujuhtme taaskasutus ja eelkompileeritud vahemälu tabamus
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Eksklusiivne tehing: kui funktsioon viskab vea või saab asünkroonse tühistamise, saadetakse protect_from_cancel kaudu ROLLBACK
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Luba mitme võrdväärse PostgreSQL sõlme jaoks kõrge käideldavuse marsruutimine ja ainult lugemise uuesti proovimine:

```moonbit
// Toetab komaga eraldatud mitme sõlme ühendusstringi parsimist ja paralleelset (hedge) ühenduse loomist
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() pakendab Executor liidest; transpordi katkemisel tehakse tõrke ülevõtmine ja turvaline uuesti proovimine
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Kirjutav päring ei kordu pärast ühenduse katkemist vaikselt
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Jõudluse optimeerimise disain

- Ühine [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` täisduplex-mikropartiide liitmine (`auto_pipeline` on vaikimisi sisse lülitatud, seda saab reguleerida või välja lülitada parameetritega `auto_pipeline` ja `auto_pipeline_limit`): sama ühenduse samaaegsed päringud saadetakse välja planeerimislõikude mikropartiide kirjutamise liitmise kaudu, vastused paigutatakse traadijärjekorra järgi tagasi Leader-Followeri lugemiskorutiinides
- Ribaväline päringu tühistamine ja jälgitavus: `Client` salvestab käestlusetapis `BackendKeyData`, saab `cancel_query()` kaudu saata `CancelRequest`, et katkestada serveri aeglased päringud, toetab `cancel_on_timeout` ajastatud tühistamist ning `on_query` konksu SQL-i kestuse salvestamiseks
- `COPY` voogedastuslik import/eksport: eksklusiivse kanali kaudu toetab sünkroonselt `copy_in` pakkepõhist kirjutamist ja `copy_out` kaadrikaupa tagasikutsega väljundit, koos piiratud ühenduste basseini `Pool`-iga, mis isoleerib samaaegseid tehinguid
- `@lru.Lru` eelkompileeritud lausete vahemälu, binaarsete tulemusveergude dekodeerimine ja single-flight deduplikatsioon: sama kujuga SQL-i eelkompileeritud käepidemed puhverdatakse parameetri OID järgi jaotatuna; esmakordsel vahemällu kandmisel arvutatakse `@pg_proto.supports_binary_result` põhjal ette `result_formats`; vahemälu tabamuse korral täitmisel taotletakse binaarset tulemusvormingut veergudele, millel on natiivne binaarne dekodeerimisvõime, samas kui kohandatud `type_map` või kuupäeva-aja veergude puhul säilitatakse tekstivorming; sama SQL-i samaaegsel külmkäivitusel koondatakse eelkompileerimispäringud `@rt.Waiter` kaudu; vahemälu väljaheitmisel liidetakse `Close(S)` sõnum uue lause ühte edasi-tagasi reisi
- Tehingu oleku kaitse: takistatakse palja `BEGIN`, `COMMIT`, `ROLLBACK` saatmist väljaspool `with_tx`-i; kui `with_tx`-i sees tekib erand või väline `@rt.race` tühistab, saadetakse mitte-tühistatavas piirkonnas tagasi `ROLLBACK`

## Liidese kirjeldus

### Konfiguratsioon ja iseseisev klient

- `Config::from_url(url)`: `postgres://` / `postgresql://` ühendusstringi parsimine, toetab `sslmode` (`prefer` / `allow` määrab `tls_optional`, kui server keeldub TLS-ist, lülitub tagasi lihttekstile; `require` / `verify-*` nõuab TLS-i), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` ja `auto_pipeline`; `Config` toetab lisaks `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` ja `dialer` konfiguratsiooni
- `Client`：`connect(conf)`、`connect_with(tr, conf)`、`with_client(conf, f)`、`query`、`query_one`、`query_scalar`、`exec`、`simple_query`、`with_tx`、`ping()`、`copy_in`、`copy_out`、`backend_key`、`cancel_query`、`auto_pipeline_enabled`、`flush_count`、`is_idle()`、`is_closed()`、`in_transaction()`、`transaction_status()`、`server_parameter(name)`、`next_notification()`、`try_next_notification()`、`take_notices()`、`set_type_decoder`、`close()`、`close_graceful()`
- `Notification`：asünkroonse teavituse struktuur, sisaldab `pid`、`channel`、`payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: semaforipõhine piiratud asünkroonne ühendusbassein, toetab `with_conn`、`with_tx`、`idle_count()`、`total_count()`、`is_closed()`、`close()` ja rakendab `Executor`i
- `Executor`, `Tx`, `QueryResult`, `Row`: `Executor` rakendajal on vaja pakkuda ainult `query` ja `simple_query`; `query_one` ja `exec` pakuvad `query` põhjal vaiketalitlusi

### Kõrgsaadavusega võrdsete klientide ja veatüübid

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: `node : Config` abil taaskasutatakse ühe sõlme konfiguratsioonimalli ning kombineeritakse võrdsõlmede kogumi, taoganemis- ja hedgeerimisparameetritega, mida koordineerib [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: rakendab `Executor`-i ainult lugemiseks mõeldud marsruutide jaoks ning pakub `query_scalar`-i, et hoidla logika saaks lülituda võrdsele kopeiasõlmele või samale põhiinstantsile
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; pakub meetodeid `is_transport()` ja `message()`

Alusprotokollide kodeerimise ja dekodeerimise kohta vt [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Kohalike konteinerite testimine

Kataloog sisaldab kahe sõlmega PostgreSQL SCRAM-SHA-256 testimiskeskkonda; vt [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Seadistage `ANYDB_LIVE_DOCKER=1` ja käivitage `moon test --target native pg`, et teostada päris andmebaasi lõpust lõpuni integreerimistest.
