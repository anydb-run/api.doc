# pg

MoonBit аша тулысынча тере төзелгән асинхрон PostgreSQL клиент; уртак конвейер һәм транспорт катламы нигезендә Native һәм Cloudflare Workers `cloudflare:sockets` Wasm-GC максатларын хуплый.

SCRAM-SHA-256 / MD5 / ачык текст аутентификациясен, туры TLS һәм StartTLS яңартуын, параллель конвейер сорауларын, `with_tx` эксклюзив автоматик кире кайтару транзакцияләрен, `@lru.Lru` нигезендәге билгеләнгән күләмле алдан компиляцияләнгән сорау кэшын, кэш эзләү уңышсыз булганда бер юнәлешле алдан компиляцияне берләштерүне, `LISTEN` / `NOTIFY` асинхрон хәбәр каналларын, чикләнгән тоташулар пулын (`Pool`), шулай ук берничә пир-энд арасында резервкә күчүне һәм тоташуларны хәбәрләштереп төзүне (`PeerClient` һәм `ReadOnly`) хуплый.

## Куллану мисалы

`moon.pkg` файлына кертегез:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Тоташу юлы ярдәмендә бер PostgreSQL серверына тоташып, параллель сораулар һәм транзакцияләр башкарыгыз:

```moonbit
// URI ярдәмендә конфигурация төзегез һәм with_client аша тоташуны автоматик ябарга тапшырыгыз
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Бер үк тоташу эчендә параллель конвейер кабат кулланылышы һәм алдан компиляцияләнгән сораулар кэшеннән эзләү уңышы
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Эксклюзив транзакция: функция хата бирсә яки асинхрон юкка чыгару килеп керсә, protect_from_cancel аша ROLLBACK җибәрелә
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Берничә PostgreSQL пир-энд төененә юнәлтелгән югары җитештерүчәнлек юнәлеш бирүне һәм ялгыз укучы режимда кабатлауны кабызыгыз:

```moonbit
// Комма белән аерылган берничә төенле тоташу юлын аеруны һәм тоташуларны хәбәрләштереп төзүне хуплый
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() Executor интерфейсын каплый; транспорт өзеккән очракта резервкә күчеп имин рәвештә кабатлый
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Язу сораулары тоташу өзеккәннән соң тын гына кабатланмый
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Җитештерүчәнлекне яхшырту дизайны

- Уртак [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` тулы дуплекс микропакетларны берләштерү (`auto_pipeline` дефолт рәвештә кабызылган; `auto_pipeline` һәм `auto_pipeline_limit` ярдәмендә көйләргә яки сүндерергә мөмкин): бер үк тоташудагы параллель сораулар планлаштыручы тарафыннан микропакетларга берләштерелеп җибәрелә, ә җаваплар Leader-Follower уку корутиннарында сызык буенча үз урынына кайтарыла
- Транспорттан тыш сорауны юкка чыгару һәм күзәтүчәнлек: `Client` кул селтәшү этабында `BackendKeyData` мәгълүматын теркәй; `cancel_query()` аша `CancelRequest` җибәреп сервердагы әкрен сорауларны туктатырга мөмкин, `cancel_on_timeout` белән вакыт буенча юкка чыгаруны һәм `on_query` хукы аша SQL вакытын теркәүне хуплый
- `COPY` агымлы импорт-экспорт: эксклюзив канал аша синхрон рәвештә `copy_in` күпләп язу һәм `copy_out` кадр саен callback белән чыгару хуплана; параллель транзакцияләрне аерым тотарга чикләнгән тоташулар пулы `Pool` ярдәм итә
- `@lru.Lru` алдан компиляцияләнгән сорау кэше, бинар нәтиҗә баганаларын декодлау һәм бер юнәлешле дубликатларны бетерү: бер үк формалы SQL сораулары параметр OID буенча сегментларга бүленеп, алдан компиляцияләнгән дескрипторлар кэштә саклана; таблица беренче тапкыр кэшкә кергәндә `@pg_proto.supports_binary_result` нигезендә `result_formats` алдан исәпләнә. Кэш эзләве уңышлы булганда, натив бинар декодлау мөмкинлеге булган баганалар өчен бинар нәтиҗә форматы сорала, ә махсус `type_map` яки дата-вакыт баганалары өчен текст форматы саклана. Параллель салкын стартта бер үк SQL сораулары `@rt.Waiter` аша берләштерелә; кэштан чыгарганда `Close(S)` хат яңа сорауның бер юнәлешле җавабына берләштерелә
- Транзакция халәтен саклау: `with_tx` тышында ялгыз `BEGIN`, `COMMIT`, `ROLLBACK` җибәрүне тыя; `with_tx` эчендә ялгышлык яки тышкы `@rt.race` отмены булса, тухтатылмый торган бүлектә `ROLLBACK` җибәрелә

## Интерфейс тасвиры

### Конфигурация һәм бер машина клиент

- `Config::from_url(url)`: `postgres://` / `postgresql://` тоташу юлын парсинглый, `sslmode` (`prefer` / `allow` — `tls_optional` куя, сервер TLS-ны кире бастырганда ачык мәгълүматка кайта; `require` / `verify-*` — TLS таләп итә), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` һәм `auto_pipeline`; `Config` өстәвенә `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` һәм `dialer` конфигурацияләрен дә яклый
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: асинхрон хәбәр итү структурае, `pid`, `channel`, `payload` үзәләрен эчә ала
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: семафор нигезендә чикле асинхрон тоташу пулы, `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` ысулларын тәэмин итә һәм `Executor` гамәл кыла
- `Executor`, `Tx`, `QueryResult`, `Row`: `Executor` гамәлләштерүчесе `query` һәм `simple_query` гына бирергә тиеш; `query_one` һәм `exec` `query` нигезендә стандарт гамәлләштерүне тәкъдим итә

### Югары мөмкинлекле пир-клиентлар һәм хата төрләре

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)` — `node : Config` аша бер төенле конфигурация шаблонын кабат куллана, пир-төеннәр җыелмасын, яшеренү вакыты һәм каршы тору параметрларын берләштереп [peer](https://github.com/anydb-run/api/tree/main/peer) аша идарә ителә
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: ялгыз уку юнәлеше өчен `Executor` гамәлләштерүен тәкъдим итә һәм `query_scalar` ысулын бирә; склад логикасына пир-төеннәрнең уку күчермәләре яки бер үк төп инстанс арасында күчәргә мөмкинлек бирә
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed` — `is_transport()` һәм `message()` ысулларын тәкъдим итә

Төп дәрәҗәдәге протокодны кодлау һәм декодлау турында [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto) бүлеген карагыз.

## Җирле контейнерларда сынау

Каталогта ике төенле PostgreSQL SCRAM-SHA-256 сынау мохите урнашкан; [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml) файлын карагыз. `ANYDB_LIVE_DOCKER=1` параметрын билгеләп `moon test --target native pg` командасын эшләткәндә чын базаның очтан-очка интеграция сынаулары үткәрелә.
