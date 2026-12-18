# pg

MoonBit hutsean gauzatutako PostgreSQL bezero asinkronoa, kanal partekatuetan eta garraio-geruzan oinarritua; Native eta Cloudflare Workers-eko `cloudflare:sockets` Wasm-GC helburuak babesten ditu.

SCRAM-SHA-256 / MD5 / testu argiko autentifikazioa, TLS zuzena eta StartTLS berritzea, kanal-eskaera konkurrenteak, `with_tx`-ren bidezko esklusibo eta automatikoki atzeraegiteko transakzioak, `@lru.Lru`-n oinarritutako edukiera finkoko aurrekonpilatutako esaldien txanpona, bidai bakarreko txanpon-eztabaidako aurrekonpilazioen bateratzea, `LISTEN` / `NOTIFY` bidezko abisuen kanal asinkronoa, lotura-putzu mugatua (`Pool`) eta hainbat pareko arteko hutsegite-transferentzia eta lotura-kontrako

## Erabilera-adibideak

Sarratu `moon.pkg`-n:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Konektatu PostgreSQL bakarra konektatze-kate bidez eta egin kontsultak eta transakzioak paraleloan:

```moonbit
// URI bidez eraiki konfigurazioa eta `with_client` erabili itxera automatikoki kudeatzeko
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Konexio berean pipeline paraleloaren bererabilera eta precompile-cache-eko eraginkortasuna
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Transakzio exclusiboa: funtzioak errore bat jaurtitzen duenean edo asinkronoak bertan behera utzita gertatzen denean, `protect_from_cancel` bidez bidali `ROLLBACK`
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Abiarazi eskuragarritasun handiko routing eta soilik irakurketako berrizketa PostgreSQL node pare anitzentzat:

```moonbit
// Komaz bereizitako hainbat nodoren konektzio-kateen analisia eta hedge-eko konektazioak
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // `read_only()`-k `Executor` interfazea enkapsulatu du; transferentzia hautsita fault-switch egin eta segurtasunez berrizten du
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Idazketa-kontsultak ez dira isilunean berriro bidaltzen konexioa hautsita gero
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Prestazio-optimizazio diseinua

- Partekatutako [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` bitzidorun mikro-bat lotura (`auto_pipeline` lehenespenez zabalita, `auto_pipeline` eta `auto_pipeline_limit` bidez erregulatu edo itzaitzeko aukerapea): konexio berean dauden eskaera paraleloak eskedutako mikro-bat idazketetan elkartuta bidaltzen dira, erantzunak Leader-Follower irakurketa-korretan lerro-ordena errespetatuz kokatzen dira
- Bandaz kanpoko kontsulta bertan behera utzea eta ikusgarritasuna: `Client`-ak esku-hartu fasean `BackendKeyData` erregistratzen du, `cancel_query()` bidez `CancelRequest` bidali dezake zerbitzarianako kontsulta motelak gelditzeko, `cancel_on_timeout` denbora-mugako bertan behera utketa eta `on_query` harrapatzeak SQL-aren iraupena erregistratzeko
- `COPY` fluxu ordu/esportazioa: kanal exklusibo bidez sinkronizatuta, `copy_in` bulk-idazketa eta `copy_out` frame-ka harrapatze-irteera babestuta, `Pool` muga konektzio-poolak paralelo transakzioak isolatzen ditu
- `@lru.Lru` precompile-enuntziatuen cachea, binario-eremuen deskodektzea eta single-flight desdobladoa: forma bereko SQL-ak parametroen OIDen arabera zatikatuta precompile-enuntziatuen cachean gordetzen dira; lehen aldiz cachean sartzean `@pg_proto.supports_binary_result`-ren arabera aurrez kalkulatu `result_formats`, cache-eraginkortasunean binario-deskodektzeko gai diren zutabeentzat binario emaitza-formatua eskatzen du eta pertsonalizatutako `type_map` edo data-ordutegi zutabeentzat testu formatua mantentzen du; paraleloan lehenengo abian dauden SQL berrak `@rt.Waiter` bidez precompile-eskaerak elkartzen dira; cache-ek kaltetzen denean `Close(S)` mezuak enuntziazio berriaren solas-igorpen bateran batu egiten dira
- Transakzio-egoera babesa: `with_tx`-tik kanpo `BEGIN`, `COMMIT`, `ROLLBACK` hilutsuak bidaltzea oztopatzen da; `with_tx` barruan akats bat gertatzen denean edo kanpoko `@rt.race` bertan behera utketa gertatzen denean, ez-bertan-behera-daitekegun eskualdean `ROLLBACK` bidaltzen da

## Interfazeen azalpena

### Konfigurazioa eta bezero bakarrak

- `Config::from_url(url)`: `postgres://` / `postgresql://` konektzio-kateen analisia, `sslmode` onartzen du (`prefer` / `allow` `tls_optional` ezartzen du, zerbitzariak TLS ukatzen duenean argi testura berrera itzuli; `require` / `verify-*` TLS eskatzen du), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` eta `auto_pipeline`; `Config`-k `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` eta `dialer` konfigurazioa ere onartzen du
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: asinkronoaren agerraldi-egitura, `pid`, `channel`, `payload` izeneko eremuekin
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: semaforean oinarritutako muga asinkrono konektzio-poola, `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` babesten ditu eta `Executor` inplementatzen du
- `Executor`、`Tx`、`QueryResult`、`Row`: `Executor`-ren implementatzaileak `query` eta `simple_query` soilik eman behar ditu; `query_one` eta `exec`-ek `query`-an oinarritutako lehenetsitako implementazioak eskaintzen dituzte

### Altu erabilgarritasuneko peer-klientea eta errore motak

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: `node : Config` bidez nodo bakarreko konfigurazioaren txantiloiak berrerabiltzen da, eta peer-multzoa, atzerapen- eta hedge parametroekin batera, [peer](https://github.com/anydb-run/api/tree/main/peer) moduluak kudeatzen du
- `PeerClient`: `connect(conf)`、`with_peer(conf, f)`、`read_only()`、`exec`、`query`、`query_one`、`query_scalar`、`simple_query`、`with_tx`、`ping()`、`active_peer()`、`is_closed()`、`reconnect()`、`close()`
- `ReadOnly`: irakurketa-soilik bideratzeentzat `Executor` bat inplementatzen du eta `query_scalar` eskaintzen du, biltegiko logikak peer nodo esklaboen edo master-instance beraren artean txandakatzeko
- `PgError`: `Transport(String)`、`Protocol(String)`、`Auth(String)`、`Server(@pg_proto.ServerError)`、`Decode(String)`、`Timeout`、`Closed`; `is_transport()` eta `message()` metodoak eskaintzen ditu

Beheko protokoloaren kodeketa-deskodeketa [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto) atalean aurkitzen da.

## Tokiko edukiontzietako probak

Katalogoan bi nodo dituen PostgreSQL SCRAM-SHA-256 proba-ingurunea barne hartzen da; ikus [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Ezarri `ANYDB_LIVE_DOCKER=1` eta exekutatu `moon test --target native pg` datu-base benetako baten muturretik muturrerako integrazio-probak egiteko.
