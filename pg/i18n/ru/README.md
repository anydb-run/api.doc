# pg

Асинхронный клиент PostgreSQL, полностью реализованный на MoonBit; на основе разделяемого конвейера и транспортного слоя поддерживает нативные цели и Wasm-GC для Cloudflare Workers `cloudflare:sockets`.

Поддержка аутентификации SCRAM-SHA-256 / MD5 / в открытом виде, Direct TLS и перехода через StartTLS, параллельных конвейерных запросов, эксклюзивных транзакций с автоматическим откатом через `with_tx`, кэша предварительной компиляции с фиксированной ёмкостью на основе `@lru.Lru`, объединения предварительной компиляции при промахе кэша за один цикл обмена, асинхронных каналов уведомлений `LISTEN` / `NOTIFY`, ограниченного пула соединений (`Pool`), а также отказоустойчивого переключения между несколькими узлами и создания соединений с хеджированием (`PeerClient` и `ReadOnly`).

## Примеры использования

Подключите в `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Подключитесь к одиночному экземпляру PostgreSQL через строку подключения и выполните параллельные запросы и транзакции:

```moonbit
// Постройте конфигурацию из URI и автоматически освободите соединение через with_client
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Параллельное повторное использование конвейера в рамках одного соединения и попадание в кэш предварительной компиляции
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Эксклюзивная транзакция: при исключении в функции или асинхронной отмене через protect_from_cancel отправляется ROLLBACK
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Включите высокодоступную маршрутизацию и повторные попытки для чтения для нескольких узлов PostgreSQL:

```moonbit
// Поддержка разбора строки подключения с несколькими узлами через запятую и создания соединений с хеджированием
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() инкапсулирует интерфейс Executor; при обрыве соединения выполняется переключение на резервный узел и безопасный повтор
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Записывающие запросы после обрыва соединения не будут молча повторяться
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Проектирование оптимизаций производительности

- Разделяемый [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` с полнодуплексным объединением микропакетов (`auto_pipeline` включён по умолчанию; регулируется или отключается через `auto_pipeline` и `auto_pipeline_limit`): параллельные запросы на одном соединении объединяются в микропакеты для записи через планировщик, а ответы возвращаются в исходном порядке в корутинах чтения Leader-Follower
- Внеполосная отмена запросов и наблюдаемость: `Client` на этапе рукопожатия фиксирует `BackendKeyData`, что позволяет через `cancel_query()` отправить `CancelRequest` для прерывания медленных запросов на сервере; поддерживаются отмена по таймауту через `cancel_on_timeout` и хук `on_query` для регистрации времени выполнения SQL
- `COPY` — потоковый импорт/экспорт: через выделенный канал синхронно поддерживает пакетную запись `copy_in` и пофреймовый вывод через обратный вызов `copy_out`; совместно с ограниченным пулом соединений `Pool` изолирует параллельные транзакции
- `@lru.Lru` — кэширование предкомпилированных выражений, декодирование бинарных столбцов результатов и дедупликация single-flight: для SQL одинаковой формы дескрипторы предкомпилированных выражений кэшируются по фрагментам, определяемым OID параметров; при первом добавлении таблицы в кэш `result_formats` вычисляются заранее на основе `@pg_proto.supports_binary_result`; при попадании в кэш для столбцов с нативной поддержкой бинарного декодирования запрашивается бинарный формат результата, а для пользовательских `type_map` или столбцов даты/времени сохраняется текстовый формат; при параллельном холодном запуске одинаковых SQL-запросов запросы предкомпиляции объединяются через `@rt.Waiter`; при вытеснении из кэша сообщения `Close(S)` объединяются в единый round-trip нового выражения
- Защита состояния транзакции: запрещает отправку «голых» `BEGIN`, `COMMIT`, `ROLLBACK` вне `with_tx`; при возникновении исключения внутри `with_tx` или отмене через внешний `@rt.race` в неотменяемой области отправляется `ROLLBACK`

## Описание интерфейса

### Конфигурация и автономный клиент

- `Config::from_url(url)`: разбор строк подключения `postgres://` / `postgresql://`, поддержка `sslmode` (`prefer` / `allow` задают `tls_optional`, при отказе сервера от TLS — откат к незашифрованному соединению; `require` / `verify-*` требуют TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` и `auto_pipeline`; `Config` дополнительно поддерживает `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` и `dialer`
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: структура асинхронного уведомления, содержит `pid`, `channel`, `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: ограниченный асинхронный пул соединений на основе семафора, поддерживает `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` и реализует `Executor`
- `Executor`, `Tx`, `QueryResult`, `Row`: реализациям `Executor` достаточно реализовать `query` и `simple_query`, а `query_one` и `exec` получают реализации по умолчанию на основе `query`

### Высокодоступные одноранговые клиенты и типы ошибок

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: через `node : Config` повторно используется шаблон конфигурации для одного узла, который в сочетании с набором одноранговых узлов и параметрами отката и хеджирования используется для планирования в [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: реализует `Executor` для маршрутизации только для чтения и предоставляет `query_scalar`, позволяя логике репозитория переключаться на одноранговые реплики или на тот же основной экземпляр
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; предоставляет методы `is_transport()` и `message()`

Кодирование и декодирование базового протокола описаны в [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Тестирование в локальных контейнерах

В каталоге содержится тестовая среда PostgreSQL с двумя узлами и аутентификацией SCRAM-SHA-256 — см. [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Установите `ANYDB_LIVE_DOCKER=1` и выполните `moon test --target native pg`, чтобы запустить сквозные интеграционные тесты с реальными базами данных.
