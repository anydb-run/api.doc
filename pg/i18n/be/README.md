# pg

Асінхронны PostgreSQL-кліент, цалкам рэалізаваны на MoonBit, які на аснове агульнага канала і транспартнага ўзроўню падтрымлівае цэлі Native і Wasm-GC `cloudflare:sockets` для Cloudflare Workers.

Падтрымлівае аўтэнтыфікацыю SCRAM-SHA-256 / MD5 / адкрытым тэкстам, абнаўленне да Direct TLS і StartTLS, адначасовыя запыты праз канал, эксклюзіўныя транзакцыі з аўтаматычным адкатам праз `with_tx`, кэш прэкампіляваных запытаў фіксаванага аб'ёму на аснове `@lru.Lru`, аб'яднанне прэкампіляваных запытаў пры пропуску кэша за адзін ход туды-назад, асінхронны канал паведамленняў `LISTEN` / `NOTIFY`, абмежаваны пул злучэнняў (`Pool`), а таксама пераключэнне пры збоях паміж некалькімі раўнапраўнымі вузламі і супрацьдзеянне адначасоваму ўстанаўленню злучэнняў (`PeerClient` і `ReadOnly`).

## Прыклад выкарыстання

Падключыце ў `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Падключыцеся да аднавузловага PostgreSQL праз радок злучэння і выконвайце адначасовыя запыты і транзакцыі:

```moonbit
// Стварыце канфігурацыю праз URI і аўтаматычна закрыце яе з дапамогай with_client
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Адначасовае шматразовае выкарыстанне канала і трапленне ў кэш прэкампіляваных запытаў у межах аднаго злучэння
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Эксклюзіўная транзакцыя: калі функцыя выклікае памылку або адбываецца асінхронная адмена, праз protect_from_cancel адпраўляецца ROLLBACK
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Уключыце маршрутызацыю з высокай даступнасцю і паўторныя спробы толькі для чытання пры працы з некалькімі раўнапраўнымі вузламі PostgreSQL:

```moonbit
// Падтрымлівае разбор радка злучэння з некалькімі вузламі, раздзеленымі коскамі, і супрацьдзеянне адначасоваму ўстанаўленню злучэнняў
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() інкапсулюе інтэрфейс Executor; пры разрыве транспартнага злучэння адбываецца пераключэнне на запасны вузел і бяспечнае паўтарацце запыту
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Пасля разрыву злучэння падчас запісу запыты не будуць ціха паўтарацца
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Праект аптымізацыі прадукцыйнасці

- Агульны [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` з поўнадуплексным аб'яднаннем мікрапартый (па змаўчанні `auto_pipeline` уключаны; яго можна наладжваць або адключаць праз `auto_pipeline` і `auto_pipeline_limit`): адначасовыя запыты на адным злучэнні пасля планавання запісваюцца мікрапартыямі і адпраўляюцца разам, адказы ў каватэках чытання Leader-Follower размяшчаюцца ў парадку атрымання
- Пазаштатная адмена запытаў і назіральнасць: на этапе ўзаемнага падтверджання `Client` запісвае `BackendKeyData`, пасля чаго праз `cancel_query()` можна адправіць `CancelRequest` і спыніць павольны запыт на серверы; падтрымліваюцца адмена па таймаўце праз `cancel_on_timeout` і фіксацыя часу выканання SQL праз хук `on_query`
- Струменевы імпарт і экспарт праз `COPY`: дзякуючы эксклюзіўнаму каналу сінхронна падтрымліваюцца пакетны запіс праз `copy_in` і пафрэймавы выклік зваротнай функцыі пры `copy_out`; разам з абмежаваным пулам злучэнняў `Pool` гэта ізалюе адначасовыя транзакцыі
- Кэш прэкампіляваных запытаў на аснове `@lru.Lru`, дэкадаванне слупкоў з двайковымі вынікамі і аднаразовае выдаленне дублікаў: прэкампіляваныя дескрыптары кэшуюцца па аргументах OID для SQL-запытаў адной формы; пры першым занесенні табліцы ў кэш на аснове `@pg_proto.supports_binary_result` загадзя разлічваюцца `result_formats`; пры трапленні ў кэш для слупкоў, здольных да натывнага дэкадавання ў двайковым фармаце, запрашваецца двайковы фармат вынікаў, а для карыстальніцкіх `type_map` і слупкоў даты і часу захоўваецца тэкставы фармат; падчас адначасовага халоднага запуску аднолькавага SQL запыты на прэкампіляцыю аб'ядноўваюцца праз `@rt.Waiter`; пры выдаленні з кэша паведамленні `Close(S)` аб'ядноўваюцца з новымі запытамі ў адным ходзе туды-назад
- Абарона стану транзакцыі: забараняе адпраўляць асобныя `BEGIN`, `COMMIT` і `ROLLBACK` па-за `with_tx`; пры ўзнікненні выключэння ўнутры `with_tx` або знешняй адмене праз `@rt.race` у неадменнай вобласці адпраўляецца `ROLLBACK`

## Апісанне інтэрфейсаў

### Канфігурацыя і аднавузловы кліент

- `Config::from_url(url)`: разбірае радкі злучэння `postgres://` / `postgresql://`, падтрымлівае `sslmode` (значэнні `prefer` / `allow` задаюць `tls_optional` і пераходзяць да адкрытага тэксту, калі сервер адмаўляе TLS; `require` / `verify-*` патрабуюць TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` і `auto_pipeline`; `Config` таксама падтрымлівае наладжванне `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` і `dialer`
- `Client`：`connect(conf)`、`connect_with(tr, conf)`、`with_client(conf, f)`、`query`、`query_one`、`query_scalar`、`exec`、`simple_query`、`with_tx`、`ping()`、`copy_in`、`copy_out`、`backend_key`、`cancel_query`、`auto_pipeline_enabled`、`flush_count`、`is_idle()`、`is_closed()`、`in_transaction()`、`transaction_status()`、`server_parameter(name)`、`next_notification()`、`try_next_notification()`、`take_notices()`、`set_type_decoder`、`close()`、`close_graceful()`
- `Notification`：асістронная структура апавяшчэння, якая змяшчае `pid`, `channel`, `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`：абмежаваны асістронны пул злучэнняў на аснове сігналізацый, які падтрымлівае `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` і рэалізуе `Executor`
- `Executor`, `Tx`, `QueryResult`, `Row`: рэалізатар `Executor` павінен забяспечыць толькі `query` і `simple_query`; `query_one` і `exec` маюць рэалізацыю па змаўчанні на аснове `query`

### Высокадаступныя раўнапраўныя кліенты і тыпы памылак

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: з дапамогай `node : Config` паўторна выкарыстоўваецца шаблон канфігурацыі аднаго вузла, а з улікам набору раўнапраўных вузлоў і параметраў адтэрміноўкі і супрацьдзеяння арганізоўваецца планаванне з боку [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: рэалізуе `Executor` для маршрутызацыі толькі на чытанне і забяспечвае `query_scalar`, каб логіка сховішча магла пераключацца на раўнапраўныя падпарадкаваныя вузлы або на той самы асноўны інстанс
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; прадугледжаныя метады `is_transport()` і `message()`

Кадаванне і дэкадаванне базавых пратаколаў апісаныя ў [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Тэставанне ў лакальных кантэйнерах

Каталог змяшчае двухвузлавое тэставае асяроддзе PostgreSQL SCRAM-SHA-256; гл. [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Усталюйце `ANYDB_LIVE_DOCKER=1` і запусціце `moon test --target native pg`, каб выканаць канчатковае інтэграцыйнае тэставанне рэальнай базы даных.
