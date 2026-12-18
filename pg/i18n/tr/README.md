# pg

Tamamen MoonBit ile geliştirilmiş asenkron PostgreSQL istemcisi; paylaşımlı boru hattı ve aktarım katmanı üzerinden Native ile Cloudflare Workers `cloudflare:sockets` Wasm-GC hedeflerini destekler.

SCRAM-SHA-256 / MD5 / düz metin kimlik doğrulaması, Doğrudan TLS ve StartTLS yükseltmesi, eşzamanlı boru hattı istekleri, `with_tx` özel otomatik geri alma işlemleri, `@lru.Lru` tabanlı sabit kapasiteli ön derlenmiş ifade önbelleği, tek gidiş-dönüş önbellek isabetsizliğinde ön derleme birleştirme, `LISTEN` / `NOTIFY` asenkron bildirim kanalları, sınırlı bağlantı havuzu (`Pool`) ve çoklu eşler arası hata devri ile çapraz bağlantı kurma (`PeerClient` ve `ReadOnly`) desteği sağlar.

## Kullanım örnekleri

`moon.pkg` dosyasına ekleyin:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Bağlantı dizesiyle tek bir PostgreSQL sunucusuna bağlanıp eşzamanlı sorgu ve işlem yürütün:

```moonbit
// URI üzerinden yapılandırma oluşturun ve with_client ile kapatmayı otomatik yönetin
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Aynı bağlantı içinde eşzamanlı boru hattı yeniden kullanımı ve ön derleme önbellek isabeti
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Özel işlem: Fonksiyon hata attığında veya asenkron iptalle karşılaşıldığında protect_from_cancel üzerinden ROLLBACK gönderilir
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Çoklu eş PostgreSQL düğümleri için yüksek kullanılabilirlik yönlendirmesi ve salt okunur yeniden denemeyi etkinleştirin:

```moonbit
// Virgülle ayrılmış çoklu düğüm bağlantı dizesi ayr
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only(), Executor arayüzünü sarmalar; aktarım kesildiğinde yük devri yapar ve güvenli biçimde yeniden dener
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Yazma sorguları, bağlantı kesildikten sonra sessizce yeniden yürütülmez
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Performans optimizasyonu tasarımı

- Paylaşılan [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` ile tam çift yönlü mikro yığın birleştirme (`auto_pipeline` varsayılan olarak etkindir; `auto_pipeline` ve `auto_pipeline_limit` ile ayarlanabilir veya kapatılabilir): Aynı bağlantıdaki eşzamanlı istekler, zamanlayıcı diliminde mikro yığın yazma birleştirmesinden geçirilerek gönderilir; yanıtlar Leader-Follower okuma eş yordamında hattaki sıraya göre yerlerine yerleştirilir
- Bant dışı sorgu iptali ve gözlemlenebilirlik: `Client`, el sıkışma aşamasında `BackendKeyData` bilgisini kaydeder; `cancel_query()` aracılığıyla sunucudaki yavaş sorguyu sonlandırmak için `CancelRequest` gönderebilir; `cancel_on_timeout` ile zamanlanmış iptali ve SQL yürütme süresini kaydeden `on_query` kancasını destekler
- `COPY` ile akış tabanlı içe/dışa aktarma: Özel bir kanal üzerinden `copy_in` ile toplu yazmayı ve `copy_out` ile kare başına geri çağırımlı çıktıyı senkron olarak destekler; sınırlı bağlantı havuzu `Pool` ile birlikte eşzamanlı işlemleri yalıtır
- `@lru.Lru` hazırlanmış ifade önbelleği, ikili sonuç sütunu kod çözme ve singleflight tekilleştirme: Aynı yapıdaki SQL için hazırlanmış ifade tutamaçları, parametre OID'sine göre parçalanarak önbelleğe alınır; tablo ilk kez oluşturulup önbelleğe alınırken `result_formats`, `@pg_proto.supports_binary_result` temel alınarak önceden hesaplanır; önbellek isabetiyle yürütme sırasında, doğal ikili kod çözme yeteneğine sahip sütunlar için ikili sonuç biçimi istenirken özel `type_map` veya tarih-saat sütunları için metin biçimi korunur; aynı SQL'in eşzamanlı soğuk başlatmalarında hazırlama istekleri `@rt.Waiter` aracılığıyla birleştirilir; önbellekten çıkarma sırasında `Close(S)` iletisi, yeni ifadenin tek gidiş-dönüşüne eklenir
- İşlem durumu koruması: `with_tx` dışında doğrudan `BEGIN`, `COMMIT`, `ROLLBACK` gönderilmesini engeller; `with_tx` içinde bir özel durum oluştuğunda veya dışarıdan `@rt.race` ile iptal edildiğinde, iptal edilemez bir bölümde `ROLLBACK` gönderir

## Arayüz açıklamaları

### Yapılandırma ve tekil istemci

- `Config::from_url(url)`: `postgres://` / `postgresql://` bağlantı dizesi ayrıştırması; `sslmode` destekler (`prefer` / `allow`, `tls_optional` ayarını yapar ve sunucu TLS'yi reddettiğinde düz metne geri döner; `require` / `verify-*` TLS gerektirir), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` ve `auto_pipeline`; `Config` ayrıca `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` ve `dialer` yapılandırmalarını destekler
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: `pid`, `channel` ve `payload` içeren asenkron bildirim yapısı
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: Semafor tabanlı, sınırlı asenkron bağlantı havuzu; `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()` ve `close()` destekler ve `Executor` arayüzünü uygular
- `Executor`, `Tx`, `QueryResult`, `Row`: `Executor` uygulayıcıları yalnızca `query` ve `simple_query` yöntemlerini sağlamalıdır; `query_one` ve `exec` yöntemleri `query` temel alınarak varsayılan uygulama sunar

### Yüksek kullanılabilirlik eş düzeyli istemci ve hata türleri

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: `node : Config` aracılığıyla tek düğüm yapılandırma şablonu yeniden kullanılır; eş düzeyli düğüm koleksiyonu ile geri çekilme ve çakışma parametreleri birleştirilerek [peer](https://github.com/anydb-run/api/tree/main/peer) tarafından yönetilir
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: Yalnızca okuma yönlendirmesi için `Executor` uygulaması sağlar ve `query_scalar` yöntemini sunar; depo mantığının eş düzeyli ikincil düğümlere veya aynı ana örneğe geçiş yapmasına olanak tanır
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; `is_transport()` ve `message()` yöntemleri sunulur

Alta düzey protokol kodlama/çözme işlemleri için bkz. [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Yerel konteyner testleri

Dizin, iki düğümlü PostgreSQL SCRAM-SHA-256 test ortamını içerir; bkz. [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). `ANYDB_LIVE_DOCKER=1` ayarını yapıp `moon test --target native pg` komutunu çalıştırmak, gerçek veritabanı uçtan uca entegrasyon testlerini yürütmeye yeter.
