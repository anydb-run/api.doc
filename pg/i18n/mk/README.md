# pg

Асинхронен PostgreSQL-клиент реализиран целосно во MoonBit, заснован врз споделени канали и со поддршка на транспортниот слој за Native и Cloudflare Workers `cloudflare:sockets` како Wasm-GC цел.

Поддржува SCRAM-SHA-256 / MD5 / аутентификација во обичен текст, директен TLS и надградба преку StartTLS, истовремени барања преку канали, ексклузивни автоматски повратни трансакции со `with_tx`, кеш на однапред компилирани изјави со фиксен капацитет заснован врз `@lru.Lru`, спојување на однапред компилирани изјави при промашување на кешот во еден проток, асинхрон канал за известувања преку `LISTEN` / `NOTIFY`, ограничен пул на врски (`Pool`), како и префрлање при неуспех и паралелно воспоставување врски меѓу повеќе рамноправни крајни точки (`PeerClient` и `ReadOnly`).

## Пример за употреба

Вклучете го во `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Поврзете се со единечен PostgreSQL-сервер преку низа за поврзување и извршувајте истовремени прашања и трансакции:

```moonbit
// Конфигурација изградена преку URI и автоматско затворање со with_client
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Истовремено повторна употреба на канали и погодок од кешот на однапред компилирани изјави на иста врска
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Ексклузивна трансакција: при грешка во функцијата или асинхрон откажување, преку protect_from_cancel се испраќа ROLLBACK
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Вклучете високо достапно рутирање и повторен обид за читање само кон повеќе PostgreSQL-јазли:

```moonbit
// Поддршка за парсирање низа за поврзување со повеќе јазли одделени со запирки и паралелно воспоставување врски
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() го обвиткува интерфејсот Executor и при прекин на врската врши префрлање и безбедно повторување
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Прекинот на врската при пишувачко прашање не доведува до тивко повторно испраќање
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Дизајн за оптимизација на перформансите

- Споделен [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` за полнодуплексно микропакетно спојување (`auto_pipeline` е вклучен по подразбирање и може да се приспособи или исклучи преку `auto_pipeline` и `auto_pipeline_limit`): истовремените барања на иста врска се распоредуваат и испраќаат како микропакети, а одговорите се враќаат во соодветен редослед во корутините за читање на Leader-Follower
- Откажување на прашања надвор од протокот и набљудуваност: `Client` го записува `BackendKeyData` за време на ракувањето и преку `cancel_query()` може да испрати `CancelRequest` за да прекине бавно прашање на серверот; поддржани се автоматско откажување по истекување на рокот преку `cancel_on_timeout` и забележување на времето на извршување на SQL преку хукот `on_query`
- Струјен увоз и извоз преку `COPY`: преку ексклузивен канал се синхронизираат `copy_in` за групно запишување и `copy_out` за испорака со повик на секој фрејм, додека ограничениот пул на врски `Pool` ги изолира истовремените трансакции
- Кеш на однапред компилирани изјави со `@lru.Lru`, декодирање на колони со бинарни резултати и отстранување дупликати во еден проток: SQL-изјавите со иста структура се кешираат одделно според OID-овите на параметрите; при првото внесување на табела во кешот, `result_formats` се претходно пресметува според `@pg_proto.supports_binary_result`. При погодок од кешот, за колоните што можат да се декодираат директно во бинарен формат се бара бинарен формат на резултатот, додека за прилагодените `type_map` и колони со датум и време се задржува текстуален формат. При истовремено студено покретување на иста SQL-изјава, барањата за однапред компилирање се спојуваат преку `@rt.Waiter`. При исфрлање од кешот, пораките `Close(S)` се спојуваат во еден проток за новата изјава
- Заштита на состојбата на трансакцијата: се спречува испраќање на самостојни `BEGIN`, `COMMIT` или `ROLLBACK` надвор од `with_tx`; при исклучок или надворешно откажување преку `@rt.race` во `with_tx`, во неоткажливиот дел се испраќа `ROLLBACK`

## Опис на интерфејсот

### Конфигурација и клиент за единечен сервер

- `Config::from_url(url)`: парсира низа за поврзување во формат `postgres://` / `postgresql://`, со поддршка за `sslmode` (`prefer` / `allow` го поставува `tls_optional` и се враќа на обичен текст ако серверот го одбива TLS; `require` / `verify-*` бара TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` и `auto_pipeline`. `Config` дополнително поддржува `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` и конфигурација за `dialer`
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: структура за асинхрони известувања што ги содржи `pid`, `channel` и `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: ограничен асинхрон пул на врски заснован врз семафори, со поддршка за `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` и имплементација на `Executor`
- `Executor`, `Tx`, `QueryResult`, `Row`: Реализаторот на `Executor` треба само да обезбеди `query` и `simple_query`; `query_one` и `exec` добиваат стандардна имплементација врз основа на `query`

### Високо достапни рамноправни клиенти и типови на грешки

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: Преку `node : Config` се користи шаблонот за конфигурација на еден јазол, а заедно со збирката на рамноправни јазли и параметрите за откачување и хеџирање се распоредува од [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: Имплементира `Executor` за рутирање само за читање и обезбедува `query_scalar`, за логиката на складиштето да префрла меѓу рамноправни реплици или истата главна инстанца
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; обезбедува методи `is_transport()` и `message()`

Кодирањето и декодирањето на протоколот на најниско ниво се наоѓа во [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Локално тестирање со контејнери

Директориумот содржи тест-средство за PostgreSQL со два јазли и SCRAM-SHA-256; видете [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Поставете `ANYDB_LIVE_DOCKER=1` и извршете `moon test --target native pg` за да ги извршите вистинските крај-до-крај интеграциски тестови со база на податоци.
