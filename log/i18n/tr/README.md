# log

Çapraz platformlu yapılandırılmış günlük kütüphanesi (`native`, `wasm`, `wasm-gc`, `js` desteklenir), dahili paket bağımlılığı yoktur; süreler milisaniye biriminde ve bir ondalık basamakla birleştirilmiştir (örn. `ms=0.3`), modül kapsamına göre filtreleme, yavaş istek/yavaş sorgu için otomatik uyarı yükseltme desteklenir, ayrıca HTTP, `hix` RPC, PostgreSQL ve Valkey ile sorunsuz entegrasyon sağlar.

## Temel Özellikler

- **Çapraz platformlu güvenli çıktı**: `native`/`js` varsayılan olarak standart çıktıya yazar; `wasm`/`wasm-gc` varsayılan olarak boş uygulama kullanır (`spectest` içe aktarımını önlemek için). Cloudflare Workers ortamında [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) tarafından barındırıcı sistemin `console.debug`/`log`/`warn`/`error` işlevleri otomatik olarak bağlanır.
- **Birleşik süre formatı (ms, bir ondalık basamak)**: `@exec.now_us()` ve `@log.us_to_ms(...)` ile mikrosaniye düzeyinde monoton süreler toplanır; `@log.ms` ve `format_ms` tarafından bir ondalık basamak hassasiyetle milisaniye değerlerine (örn. `ms=0.3`, `ms=12.0`) dönüştürülür.
- **Çift format desteği**: İnsan tarafından okunabilir `Text` (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) ve tek satırlık `Json` (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`) formatlarını destekler.
- **Kapsam düzeyleri ve yavaşlık eşikleri**: Genel `Level` (`Debug` / `Info` / `Warn` / `Error` / `Off`), `set_scope_level` ile kapsam bazlı kontrol ve `set_slow_ms` veya ortam değişkenleriyle yapılandırma (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`) desteklenir.
- **Uçtan uca otomatik izleme noktaları**:
  - **HTTP**: `@mw.TraceLog::with_log()`, `[http]` istek yöntemini (`GET`/`PUT`/`POST` vb.), yolu, sorgu dizesini, durum kodunu, `ok` değerini, istemci IP adresini ve `ms` cinsinden geçen süreyi otomatik olarak kaydeder.
  - **`hix` RPC**: `@core.RpcConfig::default().with_log()`, `hix/gen` ile birlikte `[rpc]` işlev adını, çağrı kimliğini, kodu çözülmüş istek parametrelerini (`#derive(Debug)`), yanıt durumunu ve durum kodunu, iş mantığı hatalarını, `ok` değerini ve `ms` cinsinden geçen süreyi otomatik olarak kaydeder.
  - **PostgreSQL**: `@pg`, `[pg]` düğümünü, veritabanı adını, SQL ifadesini, parametre listesini, `ok` değerini, hatayı ve `ms` cinsinden geçen süreyi otomatik olarak kaydeder.
  - **Valkey**: `@vk`, `[vk]` düğümünü, komut veya işlem hattı özetini, parametreleri (`AUTH` ve `HELLO ... AUTH` parolaları otomatik olarak `"***"` şeklinde maskelenir), `ok` değerini, hatayı ve `ms` cinsinden geçen süreyi otomatik olarak kaydeder.

## Hızlı başlangıç

```moonbit
// Kod ile başlatma (varsayılan düzey Off'tur; testleri ve kıyaslama testlerini etkilememesi için)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// Veya ortam değişkenleriyle başlatma (örneğin LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
