# pg

Təmiz MoonBit ilə tətbiq edilmiş asinxron PostgreSQL müştərisi, paylaşılan boru kəməri və transport qatı əsasında Native və Cloudflare Workers `cloudflare:sockets` Wasm-GC hədəflərini dəstəkləyir.

Dəstəkləyir: SCRAM-SHA-256 / MD5 / açıq mətn autentifikasiyası, Direct TLS və StartTLS yüksəltməsi, paralel pipeline sorğuları, `with_tx` eksklüziv avtomatik geri qaytarma tranzaksiyası, `@lru.Lru` əsasında sabit tutumlu əvvəlcədən hazırlanmış ifadə keşi, tək gediş-dönüşdə keş buraxılması zamanı əvvəlcədən hazırlanmışların birləşdirilməsi, `LISTEN` / `NOTIFY` asinxron bildiriş kanalı, məhdud bağlantı hovuzu (`Pool`), həmçinin çoxsaylı peer-lər üçün nasazlıq keçidi və hedcinqlə bağlantı qurma (`PeerClient` və `ReadOnly`).

## İstifadə nümunəsi

`moon.pkg` faylında daxil edin:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Bağlantı sətri vasitəsilə tək PostgreSQL serverinə qoşulun və paralel sorğular və tranzaksiyalar icra edin:

```moonbit
// URI vasitəsilə konfiqurasiya qurun və with_client ilə avtomatik bağlanmanı idarə edin
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Eyni bağlantı daxilində paralel pipeline təkrar istifadəsi və əvvəlcədən hazırlanmış keş hiti
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Eksklüziv tranzaksiya: funksiya xəta atdıqda və ya asinxron ləğvlə qarşılaşdıqda protect_from_cancel vasitəsilə ROLLBACK göndərilir
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Çoxsaylı peer PostgreSQL qovşaqları üçün yüksək əlçatanlıq marşrutlaşdırması və yalnız oxuma yenidən cəhdlərini aktivləşdirin:

```moonbit
// Vergüllə ayrılmış çoxqovşaqlı bağlantı sətrinin təhlili və hedcinqlə bağlantı qurma dəstəklənir
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() Executor interfeysini əhatə edir; transport qırıldıqda nasazlıq keçidi edir və təhlükəsiz yenidən cəhd edir
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Yazma sorğuları bağlantı qırıldıqdan sonra səssizcə təkrar oynadılmır
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Məhsuldarlıq optimallaşdırılmasının layihələndirilməsi

- Paylaşılan [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` tam dupleks mikro-paket birləşdirilməsi (`auto_pipeline` standart olaraq aktivdir, `auto_pipeline` və `auto_pipeline_limit` vasitəsilə tənzimlənə və ya söndürülə bilər): eyni bağlantıdakı paralel sorğular planlaşdırma dilimlərində mikro-paket yazmaları birləşdirilərək göndərilir, cavablar isə Leader-Follower oxuma koroutinlərində ötürülmə sırasına uyğun olaraq öz yerlərinə qaytarılır
- Kanalxarici sorğu ləğvi və müşahidə edilə bilmə: `Client` əl sıxma mərhələsində `BackendKeyData` məlumatını qeyd edir, `cancel_query()` vasitəsilə `CancelRequest` göndərərək server tərəfindəki yavaş sorğunu dayandırmaq olar, `cancel_on_timeout` ilə vaxt aşımına əsaslanan ləğv və `on_query` hook-u ilə SQL icra müddətinin qeydiyyatı dəstəklənir
- `COPY` axın idxalı və ixracı: eksklüziv kanal üzərindən `copy_in` ilə kütləvi yazma və `copy_out` ilə freym-freym geri çağırış çıxışı sinxron şəkildə dəstəklənir, məhdud bağlantı hovuzu `Pool` ilə paralel tranzaksiyalar təcrid olunur
- `@lru.Lru` ilə əvvəlcədən kompilyasiya edilmiş ifadələrin keşlənməsi, binar nəticə sütunlarının dekodlaşdırılması və singleflight deduplikasiyası: eyni quruluşlu SQL üçün əvvəlcədən kompilyasiya edilmiş tutacaqlar parametr OID-lərinə görə seqmentlənərək keşlənir; cədvəl ilk dəfə yaradılıb keşə daxil edilərkən `result_formats` `@pg_proto.supports_binary_result` əsasında əvvəlcədən hesablanır, keş uyğunluğu ilə icra zamanı yerli binar dekodlaşdırma qabiliyyətinə malik sütunlar üçün binar nəticə formatı tələb olunur, xüsusi `type_map` və ya tarix-vaxt sütunları üçün isə mətn formatı saxlanılır; eyni SQL-in paralel soyuq başlatmalarında `@rt.Waiter` vasitəsilə əvvəlcədən kompilyasiya sorğuları birləşdirilir; keşdən çıxarılma zamanı `Close(S)` mesajı yeni ifadənin vahid gediş-dönüşünə birləşdirilir
- Tranzaksiya vəziyyətinin qorunması: `with_tx` xaricində yalın `BEGIN`, `COMMIT`, `ROLLBACK` göndərilməsinin qarşısı alınır; `with_tx` daxilində istisna baş verdikdə və ya xarici `@rt.race` ləğv etdikdə, ləğv edilə bilməyən bölgədə `ROLLBACK` geri göndərilir

## İnterfeys təsviri

### Konfiqurasiya və müstəqil klient

- `Config::from_url(url)`: `postgres://` / `postgresql://` bağlantı sətrinin təhlili, `sslmode` dəstəklənir (`prefer` / `allow` `tls_optional` parametrini təyin edir, server TLS-i rədd etdikdə açıq mətinə keçid edilir; `require` / `verify-*` TLS tələb edir), həmçinin `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` və `auto_pipeline` dəstəklənir; `Config` əlavə olaraq `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` və `dialer` parametrlərinin konfiqurasiyasını dəstəkləyir
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: asinxron bildiriş strukturudur, `pid`, `channel`, `payload` sahələrini ehtiva edir
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: semafor əsaslı məhdud asinxron bağlantı hovuzudur, `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` funksiyalarını dəstəkləyir və `Executor` interfeysini reallaşdırır
- `Executor`, `Tx`, `QueryResult`, `Row`: `Executor` tətbiqetmə tərəfi yalnız `query` və `simple_query` təmin etməlidir; `query_one` və `exec` `query` əsasında standart tətbiirlər təqdim edir

### Yüksək mövcudluqlu bərabər müştəri və xəta növləri

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: `node : Config` vasitəsilə tək düyün konfiqurasiya şablonundan yenidən istifadə edilir, bərabər düyünlər toplusu və təxirə salma, hedjinq parametrləri ilə birləşdirilərək [peer](https://github.com/anydb-run/api/tree/main/peer) tərəfindən idarə olunur
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- yalnız oxu marşrutu üçün `Executor` tətbiqi həyata keçirir və `query_scalar` təmin edir; anbar məntiqinin ekvivalent replika düyünü və ya eyni əsas instans arasında keçid etməsinə imkan verir
- `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed` variantlarını ehtiva edir; `is_transport()` və `message()` metodlarını təmin edir

Altdəstə protokolunun kodlaşdırma və açılması haqqında məlumat üçün [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto) bölməsinə baxın.

## Yerli konteyner sınaqları

Kataloqda iki düyünlü PostgreSQL SCRAM-SHA-256 sınaq mühiti yerləşir; ətraflı məlumat üçün [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml) faylına baxın. `ANYDB_LIVE_DOCKER=1` dəyişənini təyin edib `moon test --target native pg` əmrini işə saldıqda real verilənlər bazası üzrə ucdan uca inteqrasiya sınaqları icra olunur.
