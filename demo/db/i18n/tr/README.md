# demo/db

`native`, `wasm` ve `wasm-gc` hedeflerine yönelik veritabanı ve önbellek algılama uyumluluk kütüphanesi; komut satırı yerel hizmetleri ile uç fonksiyon girişleri arasındaki yinelenen bağlantı kodunu ortadan kaldırmak için kullanılır.

PostgreSQL ve Valkey için eş düğüm bağlantı kurma ve algılama gerçekleştirimlerini [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe) konumuna kaydeder; böylece temel iş paketinin veritabanı istemcisi bağımlılığı olmamasını sağlar.

## Kullanım ve Arayüz

Ana giriş paketinin `moon.pkg` dosyasına dahil edildikten sonra, hizmet başlatma aşamasında bir kez kaydedilmesi yeterlidir:

```moonbit
// Hizmet başlatılırken veritabanı ve önbellek algılama kancalarını kaydet
@demo_db.register()

// Algılama yapmak için doğrudan bağlantı dizesi de iletilebilir (virgülle ayrılmış çoklu eş düğüm adreslerini destekler)
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

Arayüzün dönüş değeri şu şekilde belirlenmiştir:

- Girdi boşsa veya tüm öğeler boşsa `"skipped"` döndürür

- Tüm eş düğümleri sırayla ayrıştırır ve `@pg.PeerClient::connect` (`SELECT version()` çalıştırır) veya `@vk.PeerClient::connect` (`@vk.ping` çalıştırır) yöntemini çağırır; ilk düğüm ulaşılamazsa otomatik olarak sonraki düğümlere geçer

- Algılama başarılı olursa `"ok: <sunucu tarafından döndürülen metin>"`, başarısız olursa `"err: <hata mesajı>"` döndürür

Ek bağlantı parametreleri (TLS, zaman aşımı ve kimlik doğrulama gibi) [pg](https://atomgit.com/anydb/api/tree/main/pg) ve [vk](https://atomgit.com/anydb/api/tree/main/vk) kütüphanelerinin URI ayrıştırıcılarından yeniden kullanılır.
