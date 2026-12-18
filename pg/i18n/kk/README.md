# pg

Таза MoonBit арқылы жазылған асинхронды PostgreSQL клиенті, бөлісілетін конвейер мен тасымалдау қабатына негізделіп Native және Cloudflare Workers `cloudflare:sockets` Wasm-GC нысандарын қолдайды.

Қолдау: SCRAM-SHA-256 / MD5 / жазбаша аутентификация, Direct TLS және StartTLS деңгейлендіру, қатарлап конвейерлік сұраулар, `with_tx` дедикацияланған автоматты кері орап алу транзакциясы, `@lru.Lru` негізіндегі тұрақты көлемді алдын ала жинау кешіру жадысы, бір қайталауда кешіру жадысы осымауы кезінде алдын ала жинауды біріктіру, `LISTEN` / `NOTIFY` асинхронды хабарлама арналары, шекті қосылым пулы (`Pool`) және көп торапты торапқалып ауысу мен қос қосылым құру (`PeerClient` және `ReadOnly`).

## Қолдану мысалы

`moon.pkg` ішінде енгізу:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Қосылым тізбегі арқылы жалға PostgreSQL торабына қосылып, қатарлап сұраулар мен транзакциялар орындау:

```moonbit
// URI арқылы конфигурация құрып, with_client арқылы автоматты басқарумен жабу
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Бір қосылым ішінде қатарлап конвейерлік қайта пайдалану және алдын ала жинау кешіру жадысы түйісуі
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Дедикацияланған транзакция: функция қате тастаса немесе асинхронды болдырмау кездерсе, protect_from_cancel арқылы ROLLBACK жіберіледі
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Көп торапты PostgreSQL тораптарына бағытталған жоғары қолжетімділік реттеу және тек оқу қайталауларын қосу:

```moonbit
// Үтірмен бөлінген көп торапты қосылым тізбегін талдау мен қос қосылым құруды қолдау
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() Executor интерфейсінің бетін қаптайды, тасымалдау үзілгенде торапқалып ауысып қауіпсіз қайталайды
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Жазу сұраулары үзілгеннен кейін тыныш қайта орындалмайды
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Өнімділікті жақсарту жобасы

- Бөлісілетін [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` толық эквиканалды микропартиялық біріктіру (`auto_pipeline` түпнұсқа қосылған, `auto_pipeline` мен `auto_pipeline_limit` арқылы реттеу немесе өшіру мүмкіндігі бар): бір қосылымдағы қатарлап сұраулар жоспарлау бөліктері арқылы микропартиялық жазу біріктіруімен жіберіледі, жауаптар Leader-Follower оқу копроцессорларында сызық бойынша жинақталады
- Сыртқы арна арқылы сұрауды болдырмау және бақылау мүмкіндігі: `Client` қол алысу кезеңінде `BackendKeyData` жазып алады, `cancel_query()` арқылы `CancelRequest` жіберіп сервер жағындағы баяу сұрауды тоқтатады, `cancel_on_timeout` уақытпен болдырмау және `on_query` қайшысы SQL өткізу уақытын жазып алады
- `COPY` ағынды импорт/экспорт: дедикацияланған арна арқылы синхронды `copy_in` тоқтамды жазу мен `copy_out` кадрлық қайтарым шығаруды қолдайды, шекті қосылым пулы `Pool` арқылы қатарлап транзакцияларды оқшаулайды
- `@lru.Lru` алдын ала жинау кешіру жадысы, екілік нәтиже баған талдау және бірлік қайталау қайталамасыздық: бірдей пішінді SQL параметр OID бойынша бөлінген кешіру жадысында алдын ала жиналған сөзбе сөз сабы жинақталады; алғашқы кешіру жадысына енгізу кезінде `@pg_proto.supports_binary_result` бойынша `result_formats` есептеліп, кешіру жадысы түйісуі кезінде қолтаңбалы екілік талдау мүмкіндігі бар бағандарға екілік нәтиже пішіні сұралып, нақты `type_map` немесе күн мен уақыт бағандарына мәтін пішіні сақталады; қатарлап суық бастау кезінде бірдей SQL үшін `@rt.Waiter` арқылы алдын ала жинау сұраулары біріктіріледі; кешіру жадысынан шығару кезінде `Close(S)` хабарламасы жаңа сөзбе сөздің бір қайталауына біріктіріледі
- Транзакция күйін қорғау: `with_tx` шегінде тыс жалпы `BEGIN`, `COMMIT`, `ROLLBACK` жіберуді тоқтату; `with_tx` ішінде қате немесе сыртқы `@rt.race` болдырмау кезінде, болдырмайтын аймақта `ROLLBACK` жіберіледі

## Интерфейс сипаттамасы

### Конфигурация және жалға клиент

- `Config::from_url(url)`: `postgres://` / `postgresql://` қосылым тізбегін талдау, `sslmode` қолдауы (`prefer` / `allow` мәндері `tls_optional` қояды, сервер TLS-ті қабылдамаса мәтінге оралады; `require` / `verify-*` TLS-ті талап етеді), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` және `auto_pipeline`; `Config` қосымша `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` және `dialer` конфигурациясын қолдайды
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: асинхронды хабарлама құрылымды, ішінде `pid`, `channel`, `payload` бар
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: сигналы негізіндегі шекті асинхронды қосылым пулы, `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` қолдайды және `Executor` іске асырады
- `Executor`, `Tx`, `QueryResult`, `Row` сипаттамалары: `Executor` іске асырушысы тек `query` мен `simple_query` әдістерін ұсынуы жеткілікті, ал `query_one` мен `exec` әдістері `query` негізінде әдепкі іске асыруды береді

### Жоғары қолжетімділікке ие пара-пар клиенттер және қателер типтері

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: `node : Config` арқылы жекелей түйін конфигурация үлгісін қайта пайдаланып, пара-пар түйіндер жиынымен бірге кідіріс пен хеджирлеу параметрлерін біріктіреді және [peer](https://github.com/anydb-run/api/tree/main/peer) арқылы жоспарланады
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: тек оқу бағыттауы үшін `Executor` іске асыруын ұсынып, `query_scalar` әдісін береді; репозиторий логикасына пара-пар қосалқы түйінге немесе сол басты инстансқа ауысуға мүмкіндік береді
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; `is_transport()` және `message()` әдістерін ұсынады

Төмен деңгейлі хаттаманы кодтау мен декодтау туралы [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto) бөліміне қараңыз.

## Жергілікті контейнерлердегі тестілеу

Каталогта екі түйінді PostgreSQL SCRAM-SHA-256 тестілік ортасы бар, [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml) файлын қараңыз. `ANYDB_LIVE_DOCKER=1` айнымалысын орнатып, `moon test --target native pg` командасын іске қоссаңыз, нақты дерекқордың ұштан-ұшқа интеграциялық тестілері орындалады.
