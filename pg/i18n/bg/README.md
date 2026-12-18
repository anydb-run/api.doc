# pg

Асинхронен PostgreSQL клиент, реализиран изцяло в MoonBit, който използва споделени канали и транспортния слой за поддръжка на Native и Cloudflare Workers `cloudflare:sockets` като Wasm-GC целева платформа.

Поддържа автентификация SCRAM-SHA-256 / MD5 / с обикновен текст, директен TLS и надграждане чрез StartTLS, едновременни заявки по канали, ексклузивни транзакции с автоматично връщане чрез `with_tx`, кеш на предварително компилирани инструкции с фиксиран капацитет на базата на `@lru.Lru`, обединяване на предварително компилирани инструкции при пропуск в кеша с единичен ход-и-обрат, асинхронен канал за известия чрез `LISTEN` / `NOTIFY`, ограничен пул от връзки (`Pool`) и отказоустойчиво прехвърляне между множество възли и паралелно установяване на връзки (`PeerClient` и `ReadOnly`).

## Пример за употреба

Внесете в `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Свържете се с единичен PostgreSQL чрез строка за връзка и изпълнявайте едновременни заявки и транзакции:

```moonbit
// Изградете конфигурацията чрез URI и използвайте with_client за автоматично освобождаване на ресурсите
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Едновременно повторно използване на канали и попадения в кеша на предварително компилирани инструкции в рамките на една връзка
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Ексклузивна транзакция: при изключение или асинхронно отменяне изпраща ROLLBACK чрез protect_from_cancel
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Активирайте високодостъпно маршрутизиране и повторен опит само за четене при множество PostgreSQL възли:

```moonbit
// Поддържа разпознаване на списък от възли, разделени със запетаи, и паралелно установяване на връзки
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() обгръща интерфейса Executor; при прекъсване на транспортния слой извършва отказоустойчиво прехвърляне и безопасен повторен опит
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Заявки за писане не се повтарят мълчаливо след прекъсване на връзката
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Проектиране за оптимизация на производителността

- Споделен [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` за пълнодуплексно обединяване в микропакети (`auto_pipeline` е включен по подразбиране; може да се регулира или изключи чрез `auto_pipeline` и `auto_pipeline_limit`): едновременните заявки по една и съща връзка се насочват и изпращат обединени в микропакети, а отговорите се подреждат в реда на пристигане в корутините за четене Leader-Follower
- Отмяна на заявки извън потока и наблюдаваемост: `Client` записва `BackendKeyData` по време на ръкуването; чрез `cancel_query()` може да изпрати `CancelRequest`, за да прекрати бавна заявка на сървъра; поддържа автоматично отменяне след изтичане на времето чрез `cancel_on_timeout` и хук `on_query` за записване на времето за изпълнение на SQL
- Потоков внос и износ чрез `COPY`: чрез ексклузивен канал се поддържат синхронно пакетно записване с `copy_in` и изход чрез обратни повиквания за всеки кадър с `copy_out`; паралелните транзакции се изолират чрез ограничения пул от връзки `Pool`
- Кеш на предварително компилирани инструкции чрез `@lru.Lru`, декодиране на бинарни резултатни колони и премахване на дубликати с единичен ход: SQL с еднаква структура се кешира по OID на параметрите; при първото добавяне в кеша `result_formats` се изчисляват предварително въз основа на `@pg_proto.supports_binary_result`; при попадение в кеша за колоните с нативно бинарно декодиране се заявява бинарен резултатен формат, докато за потребителски `type_map` или колони с дата и час се запазва текстов формат; при едновременни студени стартирания на един и същ SQL заявките за предварително компилиране се обединяват чрез `@rt.Waiter`; при отстраняване от кеша съобщенията `Close(S)` се обединяват в единичен ход-и-обрат за новата инструкция
- Защита на състоянието на транзакцията: предотвратява изпращането на необработени `BEGIN`, `COMMIT` или `ROLLBACK` извън `with_tx`; при изключение или външно отменяне чрез `@rt.race` в рамките на `with_tx` изпраща `ROLLBACK` в неизменяема зона

## Описание на интерфейсите

### Конфигурация и клиент за единичен възел

- `Config::from_url(url)`: разпознаване на строки за връзка `postgres://` / `postgresql://`, поддръжка на `sslmode` (`prefer` / `allow` задават `tls_optional` и при отказ на сървъра от TLS се връща към обикновен текст; `require` / `verify-*` изискват TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` и `auto_pipeline`; `Config` поддържа също `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` и конфигурация за `dialer`
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: структура за асинхронни известия, съдържаща `pid`, `channel` и `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: ограничен асинхронен пул от връзки на базата на семафори, който поддържа `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` и реализира `Executor`
- Реализаторът на `Executor` трябва да предоставя само `query` и `simple_query`; `query_one` и `exec` имат стандартна реализация на база `query`

### Високодостъпни пълноразмерни клиенти и типове грешки

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: чрез `node : Config` се използва повторно шаблонът за конфигурация на един възел и се комбинира с множество от пълноразмерни възли и параметри за отстъп и хеджиране — планиране от [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: реализира `Executor` за маршрутизиране само за четене и предоставя `query_scalar`, за да позволи на логиката на хранилището да превключва към пълноразмерни възли за четене или към същия основен екземпляр
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed` — предоставя методите `is_transport()` и `message()`

За кодирането и декодирането на базовия протокол вижте [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Локално тестване с контейнери

Директорията съдържа тестова среда с два възела на PostgreSQL SCRAM-SHA-256 — вижте [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Задайте `ANYDB_LIVE_DOCKER=1` и изпълнете `moon test --target native pg`, за да стартирате интегративни тестове от край до край с реална база данни.
