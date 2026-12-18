# pg

Цэвэр MoonBit-ээр хэрэгжүүлсэн асинхрон PostgreSQL клиент; хуваалцсан суваг болон дамжуулах давхаргын тул Native-ийн болон Cloudflare Workers `cloudflare:sockets` Wasm-GC зорилтыг дэмждэг.

SCRAM-SHA-256 / MD5 / нээлттэй текстийн баталгаажуулалт, Direct TLS болон StartTLS шинэчлэлт, давхардсан сувагийн хүсэлт, `with_tx`-ийн тусгайлан автоматаар буцаах транзакц, `@lru.Lru`-д суурилсан тогтсон багтаамжтай урьдчилан бэлтгэсэн мэдүүлгийн кэш, нэг удаагийн харилцаагаар кэшээс олдсонгүй үед урьдчилан бэлтгэсэн мэдүүлгийг нэгтгэх, `LISTEN` / `NOTIFY` асинхрон мэдэгдлийн суваг, хязгаарлагдсан холбооны багц (`Pool`) мөн олон тэнцүү талын алдааны шилжилт болон холбоо байгуулахыг тэнцвэржүүлэх (`PeerClient` болон `ReadOnly`) боломжийг дэмждэг.

## Хэрэглээний жишээ

`moon.pkg`-д оруулна уу:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Холбооны мөрөөр нэг PostgreSQL сервертэй холбогдон давхардсан хайлт болон транзакц гүйцэтгэнэ:

```moonbit
// URI-аар тохиргоо бүтээж, with_client-ээр автоматаар хаахыг менежмент хийнэ
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Нэг холбооны дотор давхардсан сувагийг дахин ашиглах болон урьдчилан бэлтгэсэн мэдүүлгийн кэшээс олох
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Тусгай транзакц: функц алдаа гаргах эсвэл асинхрон цуцалттай тулгарвал protect_from_cancel-аар ROLLBACK илгээнэ
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Олон тэнцүү талын PostgreSQL зангилаанд өндөр боломжит маршрутизаци болон зөвхөн унших давтах оролтыг идэвхжүүлнэ:

```moonbit
// Дашаар тусгаарласан олон зангилааны холбооны мөрийг задлах болон холбоо байгуулахыг тэнцвэржүүлэхийг дэмждэг
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() нь Executor интерфейсийг орооно; дамжуулалт тасарвал алдааны шилжилт хийж аюулгүйгээр давтан оролдоно
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Бичих хайлтын холбоо тасарсны дараа дуугүй дахин гүйцэтгэхгүй
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Гүйцэтгэлийн оновчлолын загвар

- Хуваалцсан [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline`-ийн бүх давхар холбооны микро багц нэгтгэл (`auto_pipeline` анхнаас идэвхтэй, `auto_pipeline` болон `auto_pipeline_limit`-аар тохируулах эсвэл унтраах боломжтой): нэг холбооны дээрх давхардсан хүсэлтүүдийг цагийн ширхэгээр микро багцаар бичиж нэгтгэн илгээх; хариуг Leader-Follower унших корутинуудад шугамын дарааллаар буцаан байршуулна
- Гаднаас хайлтыг цуцлах болон ажиглалтын боломж: `Client` нь гарын үсэг зурах үед `BackendKeyData`-г тэмдэглэж, `cancel_query()`-аар `CancelRequest` илгээн сервер дээрх удаан гүйцэтгэж буй хайлтыг зогсооно; `cancel_on_timeout`-аар хугацаагаар цуцлах болон `on_query` хук-аар SQL гүйцэтгэлийн хугацааг тэмдэглэхийг дэмждэг
- `COPY` урсгал импорт, экспорт: тусгай сувгаар синхрончлон `copy_in`-ийн багц бичлэг болон `copy_out`-ийн кадр бүрээр callback гаргалтыг дэмжиж, хязгаарлагдсан холбооны багц `Pool`-той хамт давхардсан транзакцуудыг тусгаарлана
- `@lru.Lru` урьдчилан бэлтгэсэн мэдүүлгийн кэш, хоёртын үр дүнгийн баганын декод болон давхардсан нэг удаагийн арилгалт: ижил хэлбэртэй SQL-ийг параметрийн OID-аар хувааж урьдчилан бэлтгэсэн мэдүүлгийн гарыг кэшэнд хадгална; анх удаа хүснэгт байгуулж кэшэнд оруулах үед `@pg_proto.supports_binary_result`-д үндэслэн `result_formats`-ыг урьдчилан тооцоолно. Кэшээс олдсон гүйцэтгэлд төрөл бүрийн хоёртын декодлах чадвартай баганаас хоёртын үр дүнгийн формат хүсэж, хэрэглэгчийн `type_map` эсвэл огт цаг хугацааны баганаар текстын форматаар үлдээнэ; давхардсан хүйтэн эхлэлтээр ижил SQL-ийн урьдчилан бэлтгэх хүсэлтүүдийг `@rt.Waiter`-аар нэгтгэнэ; кэшээс хасхад `Close(S)` мессежийг шинэ мэдүүлгийн нэг удаагийн харилцаанд нэгтгэнэ
- Транзакцийн төлөвийн хамгаалалт: `with_tx`-ийн гаднаас дангаар `BEGIN`, `COMMIT`, `ROLLBACK` илгээхийг хориглоно; `with_tx`-ийн дотор алдаа гаргах эсвэл гаднаас `@rt.race`-аар цуцлах үед цуцалж болохгүй бүсэд `ROLLBACK` буцаан илгээнэ

## Интерфейсийн тайлбар

### Тохиргоо болон нэг серверийн клиент

- `Config::from_url(url)`: `postgres://` / `postgresql://` холбооны мөрийг задлах; `sslmode` (`prefer` / `allow` нь `tls_optional`-ыг тохируулж, сервер TLS-ийг татгалзвал нээлттэй текст рүү буцна; `require` / `verify-*` нь TLS шаардана), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` болон `auto_pipeline`-ыг дэмждэг; `Config` нь мөн `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` болон `dialer` тохиргоог дэмжинэ
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: асинхрон мэдэгдлийн бүтэц бөгөөд `pid`, `channel`, `payload`-ыг агуулна
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: семафор дээр суурилсан хязгаарлагдмал асинхрон холбооны багц; `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()`-ыг дэмжиж, `Executor`-ыг хэрэгжүүлнэ
- `Executor`、`Tx`、`QueryResult`、`Row`: `Executor`-ийн хэрэгжүүлэгч зөвхөн `query` болон `simple_query`-г хангахад хангалттай; `query_one` болон `exec` нь `query`-д суурилсан анхдагч хэрэгжүүлэлтийг санал болгодог

### Өндөр боломжтой харилцан адил клиентүүд болон алдааны төрлүүд

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: `node : Config` ашиглан нэг зангилааны тохиргооны загварыг дахин ашиглаж, харилцан адил зангилаануудын багц болон буцаан татах, хэгжингийн параметрүүдтэй хослуулан [peer](https://github.com/anydb-run/api/tree/main/peer)-ээр зохицуулна
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: зөвхөн унших замаар `Executor`-ийг хэрэгжүүлж, `query_scalar`-ыг санал болгодог; хадгалах логик харилцан адил дагалдах зангилаа эсвэл ижил үндсэн инстанцад шилжихэд ашиглана
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; `is_transport()` болон `message()` аргуудыг санал болгодог

Доод түвшний протоколын кодчлол, тайланчлалыг [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto)-оос үзнэ үү.

## Локал контейнероор тест хийх

Хавтасанд хоёр зангилаатай PostgreSQL SCRAM-SHA-256 тестийн орчин багтсан; [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml)-ыг үзнэ үү. `ANYDB_LIVE_DOCKER=1` гэж тохируулж, `moon test --target native pg`-г ажиллуулахад бодит өгөгдлийн сангийн эцсээс эцэс хүртэлх интеграцийн тестийг гүйцэтгэнэ.
