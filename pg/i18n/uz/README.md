# pg

To‘liq MoonBit’da ishlab chiqilgan asinxron PostgreSQL mijoz dasturi; umumiy quvurlar va transport qatlamiga asoslanib, Native hamda Cloudflare Workers `cloudflare:sockets` Wasm-GC nishonlarini qo‘llab-quvvatlaydi.

SCRAM-SHA-256 / MD5 / ochik matnli autentifikatsiya, Direct TLS va StartTLS yangilanishi, parallel quvur so‘rovlari, `with_tx` orqali eksklyuziv avtomatik rollback tranzaksiyalar, `@lru.Lru` asosidagi o‘lchami belgilangan oldindan tayyorlangan so‘rovlar keshi, bitta borishda keshga tushmagan oldindan tayyorlangan so‘rovlarni birlashtirish, `LISTEN` / `NOTIFY` asinxron bildirishnoma kanallari, chegaralangan ulanishlar to‘plami (`Pool`) hamda bir nechta tengdosh tugunlar o‘rtasidagi nosozlikdan o‘tish va ulanishlarni muvozanatlashtirish (`PeerClient` va `ReadOnly`) qo‘llab-quvvatlanadi.

## Ishlatish misollari

`moon.pkg` ga kiritish:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Ulanish satri orqali yagona PostgreSQL’ga ulanish va parallel so‘rovlar hamda tranzaksiyalarni bajarish:

```moonbit
// URI orqali konfiguratsiyani tuzish va with_client yordamida yopilishini avtomatik boshqarish
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Bir ulanish ichida parallel quvurlarni qayta ishlash va oldindan tayyorlangan so‘rovlar keshiga tushish
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Eksklyuziv tranzaksiya: funksiya xato qaytarsa yoki asinxron bekor qilish yuzbersa, protect_from_cancel orqali ROLLBACK yuboriladi
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Bir nechta tengdosh PostgreSQL tugunlari uchun yuqori mavjudlikli yo‘naltirish va faqat o‘qish so‘rovlarini qayta bajarishni yoqish:

```moonbit
// Vergul bilan ajratilgan bir nechta tugunli ulanish satri tahlili va ulanishlarni muvozanatlashtirish qo‘llab-quvvatlanadi
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() Executor interfeysini o‘rab oladi; transport uzilganda nosoz
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // yozish so‘rovi uzilgandan so‘ng jimgina qayta ijro etilmaydi
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Unumdorlikni optimallashtirish dizayni

- Umumiy [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` to‘liq dupleks mikro-to‘plamli birlashtirish (`auto_pipeline` standart bo‘yicha yoqilgan, `auto_pipeline` va `auto_pipeline_limit` orqali sozlash yoki o‘chirish mumkin): bir xil ulanishdagi parallel so‘rovlar rejalashtirilgan bo‘laklarda mikro-to‘plamli yozishni birlashtirish orqali yuboriladi, javoblar esa Leader-Follower o‘qish korutinlarida liniya tartibida qayta joylashtiriladi
- Tashqi so‘rovni bekor qilish va kuzatuvchanlik: `Client` qo‘l ushlash bosqichida `BackendKeyData` ni qayd etadi, `cancel_query()` orqali `CancelRequest` yuborib serverdagi sekin so‘rovni to‘xtatish mumkin, `cancel_on_timeout` orqali vaqtli bekor qilish va `on_query` hooki orqali SQL sarflagan vaqtni qayd etish qo‘llab-quvvatlanadi
- `COPY` oqimli import/eksport: eksklyuziv kanal orqali sinxron `copy_in` ommaviy yozish va `copy_out` kadrma-kadr callback chiqarishni qo‘llab-quvvatlaydi, cheklangan `Pool` ulanishlar puli bilan parallel tranzaksiyalarni izolyatsiya qiladi
- `@lru.Lru` oldindan kompilyatsiya qilingan so‘rovlar keshi, ikkilik natija ustunlarini dekodlash va yagona nusxaga deduplikatsiya: bir xil shakldagi SQL parametr OID bo‘yicha bo‘laklab oldindan kompilyatsiya qilingan deskriptorlarni keshlaydi; birinchi marta yaratilib keshga kiritilganda `@pg_proto.supports_binary_result` asosida `result_formats` oldindan hisoblanadi, keshdan foydalanib bajarishda mahalliy ikkilik dekodlash qobiliyatiga ega ustunlar uchun ikkilik natija formati so‘raladi, boshqa tomondan maxsus `type_map` yoki sana-vaqt ustunlari uchun matn formati saqlanadi; parallel sovuq ishga tushirishda bir xil SQL uchun `@rt.Waiter` orqali oldindan kompilyatsiya so‘rovlari birlashtiriladi; keshdan chiqarishda `Close(S)` xabarlari yangi so‘rovning bir marta borib-kelishiga birlashtiriladi
- Tranzaksiya holatini himoyalash: `with_tx` tashqarisida yalang‘och `BEGIN`, `COMMIT`, `ROLLBACK` yuborishni bloklaydi; `with_tx` ichida istisno yuz bersa yoki tashqi `@rt.race` bekor qilsa, bekor qilib bo‘lmaydigan hududda `ROLLBACK` qaytarib yuboriladi

## Interfeys tavsifi

### Konfiguratsiya va bir mashinali mijoz

- `Config::from_url(url)`: `postgres://` / `postgresql://` ulanish satrini tahlil qilish, `sslmode` (`prefer` / `allow` `tls_optional` ni o‘rnatadi, server TLS ni rad etsa ochiq matnga qaytadi; `require` / `verify-*` TLS ni talab qiladi), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` va `auto_pipeline` ni qo‘llab-quvvatlaydi; `Config` qo‘shimcha ravishda `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` va `dialer` sozlamalarini qo‘llab-quvvatlaydi
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: asinxron bildirishnoma tuzilmasi, `pid`, `channel`, `payload` ni o‘z ichiga oladi
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: semaforga asoslangan cheklangan asinxron ulanishlar puli, `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` ni qo‘llab-quvvatlaydi va `Executor` ni amalga oshiradi
- `Executor`, `Tx`, `QueryResult`, `Row`: `Executor` implementatsiyachisi faqat `query` va `simple_query` metodlarini taqdim etishi kerak; `query_one` va `exec` esa `query` asosida standart implementatsiyaga ega

### Yuqori mavjudlikka ega teng huquqli mijoz va xatolik turlari

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: `node : Config` orqali bitta tugun konfiguratsiyasi shablonidan qayta foydalaniladi; teng huquqli tugunlar to'plami, kechiktirish (backoff) va muqobil ishlov berish (hedging) parametrlari bilan birgalikda [peer](https://github.com/anydb-run/api/tree/main/peer) tomonidan boshqariladi
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: faqat o'qish yo'nalishlari uchun `Executor` implementatsiyasini taqdim etadi va `query_scalar` metodini beradi; ombor mantiqiga teng huquqli o'qish tuguniga yoki asosiy instansning o'ziga o'tish imkonini beradi
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed` — `is_transport()` va `message()` metodlarini taqdim etadi

Past darajadagi protokol kodlash-dekodlash jarayoni [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto) da ko'rsatilgan.

## Mahalliy konteynerlarda sinov o'tkazish

Katalogda ikki tugunli PostgreSQL SCRAM-SHA-256 sinov muhiti mavjud; batafsil ma'lumot uchun [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml) fayliga qarang. `ANYDB_LIVE_DOCKER=1` ni sozlab, `moon test --target native pg` komandasini bajarish orqali haqiqiy ma'lumotlar bazasining uchdan uch integratsion testlarini o'tkazish mumkin.
