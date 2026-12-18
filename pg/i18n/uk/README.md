# pg

Асинхронний клієнт PostgreSQL, реалізований виключно на MoonBit, із підтримкою мішенів Native та Cloudflare Workers `cloudflare:sockets` Wasm-GC на базі спільного пайплайну та шару передачі.

Підтримка аутентифікації SCRAM-SHA-256 / MD5 / відкритого тексту, Direct TLS та ескалації StartTLS, конкурентні пайплайн-запити, ексклюзивні транзакції з автоматичним відкатуванням у `with_tx`, кеш підготовлених операторів з фіксованою місткістю на основі `@lru.Lru`, об'єднання попередніх компіляцій при промахах кешу в єдиному обміні, асинхронні канали сповіщень `LISTEN` / `NOTIFY`, обмежений пул з'єднань (`Pool`), а також failover та хеджоване з'єднання з кількома peer-вузлами (`PeerClient` та `ReadOnly`).

## Приклад використання

Імпорт у `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Підключення до одиночного PostgreSQL за рядком з'єднання та виконання конкурентних запитів і транзакцій:

```moonbit
// Створення конфігурації через URI та автоматичне керування закриттям через with_client
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Конкурентне повторне використання пайплайну та влучання в кеш підготовлених операторів у межах одного з'єднання
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Ексклюзивна транзакція: при викиді помилки в функції або асинхронній відмітці надсилається ROLLBACK через protect_from_cancel
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Увімкнення високодоступного маршрутизування та повторних спроб для читання у кількох peer-вузлів PostgreSQL:

```moonbit
// Підтримка розбору рядка з'єднання з комою розділу кількох вузлів та хеджованого з'єднання
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() інкапсулює інтерфейс Executor, при обриві передачі відбувається failover та безпечне повторення
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Запити на запис після обриву з'єднання не повторюються мовчки
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Проєктні рішення для оптимізації продуктивності

- Спільний [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` — повнодуплексне мікробатчеве об'єднання (`auto_pipeline` увімкнено за замовчуванням, регулювання або вимкнення через `auto_pipeline` та `auto_pipeline_limit`): конкурентні запити на одному з'єднанні проходять через мікробатчеве об'єднання записів розкладника та надсилаються, а відповіді повертаються у корутині читання лідер-поводир у порядку надсилання
- Позасистемне скасовування запитів і спостережність: `Client` на етапі рукостискання фіксує `BackendKeyData`, можна надіслати `CancelRequest` через `cancel_query()` для переривання повільних запитів на сервері, підтримка `cancel_on_timeout` для тайм-аутного скасування та хука `on_query` для фіксації тривалості SQL
- `COPY` — потокове імпорт/експорт: через ексклюзивний канал одночасно підтримується `copy_in` пакетне записування та `copy_out` побайтовий вивід через колбек, поєднання з обмеженим пулом з'єднань `Pool` для ізоляції конкурентних транзакцій
- Кеш підготовлених операторів `@lru.Lru`, бінарне декодування стовпців результатів та single-flight дедуплікація: SQL однакової структури кешується за OID параметрів з підготовленими дескрипторами; при першому додаванні до кешу на основі `@pg_proto.supports_binary_result` передраховується `result_formats`, при влучанні в кеш для стовпців із нативною бінарною декодування запитується бінарний формат результатів, а для власного `type_map` або стовпців дати/часу зберігається текстовий формат; при конкурентному холодному старті однакових SQL через `@rt.Waiter` об'єднуються запити на попередню компіляцію; при витісненні з кешу повідомлення `Close(S)` об'єднується в єдиний обмін нового оператора
- Захист стану транзакції: заборона надсилати «голі» `BEGIN`, `COMMIT`, `ROLLBACK` поза `with_tx`; при виникненні винятку всередині `with_tx` або зовнішній відмітці `@rt.race` надсилається `ROLLBACK` у неперериваній зоні

## Опис інтерфейсу

### Конфігурація та одиночний клієнт

- `Config::from_url(url)`: розбір рядка з'єднання `postgres://` / `postgresql://`, підтримка `sslmode` (`prefer` / `allow` встановлюють `tls_optional`, при відмові сервера від TLS відбувається відступ на відкритий текст; `require` / `verify-*` вимагають TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` та `auto_pipeline`; `Config` додатково підтримує конфігурацію `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` та `dialer`
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: структура асинхронного сповіщення, містить `pid`, `channel`, `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: обмежений асинхронний пул з'єднань на основі семафорів, підтримує `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` та реалізовує `Executor`
- `Executor`, `Tx`, `QueryResult`, `Row`: реалізатору `Executor` достатньо надати `query` та `simple_query`, а `query_one` і `exec` матимуть реалізації за замовчуванням на основі `query`

### Високодоступні однорангові клієнти та типи помилок

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: за допомогою `node : Config` повторно використовується шаблон конфігурації для одного вузла, який поєднується з набором однорангових вузлів та параметрами відступу й хеджування, а маршрутизацію здійснює [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: реалізує `Executor` для маршрутизації лише на читання та надає `query_scalar`, щоб логіка репозиторію могла перемикатися між одноранговими репліками або тією самою основною інстанцією
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; надає методи `is_transport()` та `message()`

Кодування та декодування базового протоколу описано в [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Тестування в локальних контейнерах

Каталог містить тестове середовище PostgreSQL із двома вузлами та SCRAM-SHA-256; див. [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Установіть `ANYDB_LIVE_DOCKER=1` і запустіть `moon test --target native pg`, щоб виконати інтеграційні тести з реальними базами даних.
