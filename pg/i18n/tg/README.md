# pg

Муштарии асинхронии PostgreSQL, ки комилан бо MoonBit амалӣ шудааст; бар асоси қубурҳои муштарак ва қабати интиқол ҳадафҳои Wasm-GC-и Native ва Cloudflare Workers `cloudflare:sockets`-ро дастгирӣ мекунад.

Дастгирии тасдиқи SCRAM-SHA-256 / MD5 / матни одӣ, тарқиши мустақими TLS ва баландбарории StartTLS, дархостҳои ҳамзамони қубурӣ, транзаксияҳои худкор баръаксшаванда бо `with_tx`, кэши ибораҳои пешакӣ таҳияшуда бо ҳаҷми муайян дар асоси `@lru.Lru`, муттаҳидсозии ибораҳои пешакӣ таҳияшуда ҳангоми натавонистани кэш дар як гаштугузор, канали иттилооти асинхронии `LISTEN` / `NOTIFY`, захираи пайвастшавӣ бо ҳаҷми маҳдуд (`Pool`), инчунин гузариши хато ва барқарорсозии пайвастшавӣ байни чанд ҳамто (`PeerClient` ва `ReadOnly`).

## Мисоли истифода

Дар `moon.pkg` ворид кардан:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Пайваст шудан ба PostgreSQL-и якмашина тавассути сатри пайвастшавӣ ва иҷрои дархостҳо ва транзаксияҳои ҳамзамон:

```moonbit
// Таркиб кардани конфигуратсия тавассути URI ва истифодаи `with_client` барои ба таври худкор идора кардани бастани пайвастшавӣ
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Истифодаи такрории қубурӣ ва бархӯрд ба кэши ибораҳои пешакӣ таҳияшуда дар дохили як пайвастшавӣ
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Транзаксияи махсус: ҳангоми ба вуҷуд омадани хато дар функсия ё бекоркунии асинхронӣ, тавассути `protect_from_cancel` фармоиши ROLLBACK фиристода мешавад
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Фаъол кардани роҳнамоии дастрасии баланд ва такроркунии хондан барои гиреҳҳои PostgreSQL бо чанд ҳамто:

```moonbit
// Дастгирии таҳлили сатрҳои пайвастшавии чандгиреҳӣ бо ҷудокунии бо вергул ва барқарорсозии пайвастшавӣ
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // `read_only()` интерфейси Executor-ро мепечонад ва ҳангоми қатъ шудани интиқол ба таври хатогузаронӣ иваз карда, бехатар такрор мекунад
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Пас аз қатъ шудани пайвастшавӣ дар ҳангоми иҷрои дархости навишт, иҷро ба таври хомӯш такрор намешавад
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Тарҳрезии беҳбуди самаранокӣ

- Муттаҳидсозии микропачети дуҷонибаи `Pipeline`-и [conn](https://github.com/anydb-run/api/tree/main/conn) дар байни истифодабарандагон (`auto_pipeline` аз аввал фаъол аст ва тавассути `auto_pipeline` ва `auto_pipeline_limit` танзим ё хомӯш карда мешавад): дархостҳои ҳамзамон дар як пайвастшавӣ пас аз ҷадвалбандӣ бо навиштани микропачетҳо иҷро мешаванд ва ҷавобҳо дар корутинҳои хонандаи Leader-Follower мувофиқи тартиби хаттӣ ҷойгир карда мешаванд
- Бекоркунии берун аз ҷараёни дархостҳо ва мушоҳидапазирӣ: `Client` дар марҳилаи даст додан `BackendKeyData`-ро сабт мекунад; тавассути `cancel_query()` метавон `CancelRequest` фиристода, дархостҳои сустро дар сервер қатъ кард. Инчунин бекоркунии муайяншудаи вақт бо `cancel_on_timeout` ва сабти вақти иҷрои SQL тавассути ҳукми `on_query` дастгирӣ мешаванд
- Интиқол ва содиркунии ҷараёнии `COPY`: тавассути канали махсус навиштани дастаҷамъона бо `copy_in` ва баргардондани ҳар як кадр бо `copy_out` ҳамзамон дастгирӣ мешаванд; барои ҷудо кардани транзаксияҳои ҳамзамон аз захираи пайвастшавӣ бо ҳаҷми маҳдуд `Pool` истифода мешавад
- Кэши ибораҳои пешакӣ таҳияшуда бо `@lru.Lru`, декод кардани сутунҳои натиҷаи байналӣ ва хат аз такрор дар як гаштугузор: ибораҳои SQL бо шакли яксон мувофиқи OID-и параметрҳо ба қисмҳо ҷудо шуда, дастгоҳҳои ибораҳои пешакӣ таҳияшуда кэш карда мешаванд; ҳангоми боркунии аввалини ҷадвал ба кэш, мувофиқи `@pg_proto.supports_binary_result` қаблан `result_formats` ҳисоб карда мешавад. Ҳангоми бархӯрд ба кэш, барои сутунҳое, ки декод кардани байналӣ доранд, шакли натиҷаи байналӣ дархост карда мешавад, дар ҳоле ки барои `type_map`-и муайянкуниашуда ё сутунҳои сана ва вақт шакли матнӣ нигоҳ дошта мешавад. Ҳангоми оғози сарди ҳамзамони иҷрои ҳамон SQL, дархостҳои пешакӣ таҳияшуда тавассути `@rt.Waiter` муттаҳид карда мешаванд; ҳангоми хориҷ кардани кэш, паёмҳои `Close(S)` ба як гаштугузори ягонаи ибораи нав муттаҳид карда мешаванд
- Муҳофизати ҳолати транзаксия: фиристодани `BEGIN`, `COMMIT` ё `ROLLBACK`-и одӣ берун аз `with_tx` пешгирӣ карда мешавад; ҳангоми ба вуҷуд омадани истисно дар дохили `with_tx` ё бекоркунии беруна аз ҷониби `@rt.race`, дар минтақаи ғайрибекоршаванда фармоиши `ROLLBACK` баргардонда мешавад

## Шарҳи интерфейсҳо

### Конфигуратсия ва муштарии якмашина

- `Config::from_url(url)`: таҳлили сатрҳои пайвастшавии `postgres://` / `postgresql://`, дастгирии `sslmode` (`prefer` / `allow` барои `tls_optional` муқаррар мекунад ва ҳангоми рад кардани TLS аз ҷониби сервер ба матни одӣ бармегардад; `require` / `verify-*` TLS-ро талаб мекунанд), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` ва `auto_pipeline`; `Config` инчунин `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` ва конфигуратсияи `dialer`-ро дастгирӣ мекунад
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: сохтори иттилооти асинхронӣ, ки `pid`, `channel` ва `payload`-ро
- `Pool` / `PoolConfig` / `with_pool(conf, f)`：маҷмӯи пайвастагиҳои асинхронии дорои ҳад бо такя ба семафор, ки `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()`-ро дастгирӣ мекунад ва `Executor`-ро амалӣ месозад
- `Executor`, `Tx`, `QueryResult`, `Row`: Барои татбиқи `Executor` танҳо пешниҳоди `query` ва `simple_query` кофист; `query_one` ва `exec` дар асоси `query` татбиқи пешфарз доранд

### Муштарии ҳамтои баландпадар ва навъҳои хато

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: Бо истифодаи `node : Config` қолаби конфигуратсияи якноқаравиро дубора истифода бурда, бо маҷмӯи ноқараи ҳамто ва параметрҳои фосилагузорӣ ва муқобилакунӣ муттаҳид карда, аз ҷониби [peer](https://github.com/anydb-run/api/tree/main/peer) идора мешавад
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: Барои роҳгузории танҳо-хонданӣ `Executor`-ро татбиқ карда, `query_scalar`-ро пешниҳод мекунад, то мантиқи анбор ноқараи зерии ҳамто ё намунаи асосии ҳамсораро иваз кунад
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; усулҳои `is_transport()` ва `message()`-ро пешниҳод мекунад

Барои кодгунӣ ва декодгунии протоколи поёнӣ ба [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto) нигаред.

## Санҷиш дар контейнери маҳаллӣ

Дар дохили директория муҳити санҷишӣ барои PostgreSQL SCRAM-SHA-256 бо ду ноқараро дар бар мегирад; ба [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml) нигаред. Бо муайян кардани `ANYDB_LIVE_DOCKER=1` ва иҷрои `moon test --target native pg` санҷиши интеграсионии сар-то-сари базаи додаҳои воқеиро иҷро кардан мумкин аст.
