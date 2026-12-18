# conn

PostgreSQL ve Valkey arasında paylaşılan alt katman bağlantı motoru; tam çift yönlü mikro toplu birleştirme Leader-Follower boru hatları, anahtar tabanlı tek uçuşlu bağlantı oluşturma önbellek havuzu ve sınırlı semafor tabanlı bağlantı havuzu sunar.

Tam çift yönlü soket okuma/yazma, asenkron yazma birleştirme, `@rt.pause()` toplu yazma, Leader-Follower yanıt kod çözme ve dağıtım, eşzamanlı iptal atlaması ve özel işlem geçidi aynı pakette birleştirilerek üst katman protokol istemcilerinin çerçeve ayrıştırma ve anlamsal katmana odaklanmasını sağlar. Alt katman kayan akış okuma tamponu `ReadBuf`, [buf](https://github.com/anydb-run/api/tree/main/buf) konumundadır.

## Kullanım örneği

`moon.pkg` dosyasında dahil edin:

```moonbit
import {
  "anydb/api/conn",
}
```

Aktarım katmanı ve protokol kodlama/çözme adaptörüne dayalı genel tam çift yönlü boru hattı oluşturun ve bağlantı havuzunda düğüm adresine göre bağlantıları yeniden kullanın:

```moonbit
// Codec aracılığıyla istek ve yanıt çerçeve akış protokolünü uyarlayın
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Tam çift yönlü eşzamanlı yürütme; komşu istekler dahili olarak otomatik mikro toplu birleştirilerek yazılır
let reply = pipe.execute(wire_bytes, req)

// Adrese göre bağlantıları önbelleğe alın; eşzamanlı ilk bağlantı otomatik olarak tek uçuşlu birleştirmeye dönüştürülür
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Tasarım ve performans

- Mikro toplu yazma birleştirme: Yazma karşılıklı dışlama kapısı altında gönderilecek çerçeveler önce önbelleğe alınır ve `@rt.pause()` ile mevcut mikro görev zamanlama dilimi bırakılır; aynı turda eşzamanlı iş parçacıklarından gelen mesajlar tek bir yazma işlemi halinde birleştirilir. Üst sınır `WRITE_COALESCE_LIMIT` ile belirlenir; bu, sistem çağrılarını ve uç çalışma zamanı etkileşim gidiş-dönüşlerini azaltır.
- Leader-Follower okuma yakınsaması: Aynı anda yalnızca bir lider iş parçacığı aktarım akışını okur; mesajları kuyrukta bekleyen ilk isteğe sırayla iletir veya iptal edilmiş istekleri atlar. Tamamlanmadan veya çıkış yapmadan önce bir sonraki bekleyeni uyararak okuyucu eşzamanlılık çekişmesini ve boru hattı sapmalarını önler.
- İşlem özel geçidi: `with_exclusive`, işlem veya toplu işlem tamamlanana kadar sonraki normal eşzamanlı istekleri engeller ve diğer iş parçacıklarının yazılarının işlem akışına karışmasını önler.

## Arayüz açıklaması

### Protokol adaptörü ve tam çift yönlü boru hattı

- `Codec[Req, Resp]` ve `StepResult[Resp]`: `feed`, `step` ve `on_fatal` aracılığıyla parçalı ikili girişi ve istek tamamlanma belirlemesini birbirinden ayırır; `StepResult` yapısı `NeedMore`, `Done(Resp)` ve `Failed(Error)` içerir.
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: Tam çift yönlü bir bağlantı boru hattı oluşturur.
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: Bayt dilimlerini gönderir veya doğrudan paylaşılan `@buf.ByteBuf`'a yazar ve yanıtı bekler.
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: Özel işlem geçidini kontrol eder, çerçeveleri tek adımda pompalar ve gönderir, ayrıca yazma kuyruğunun boşalmasını bekler.
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: Boru hattı durum sorgulama ve hata toparlama işlevleri.

### Bağlantı havuzu

- `Pool(is_closed~, close_conn~, closed_error~)`: Tuş bazlı single-flight yeniden kullanım bağlantı havuzu; `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()`, `length()` yöntemleri sunar
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: Semafor tabanlı sınırlı ödünç alma/bırakma bağlantı havuzu; iade sağlık kontrolü ve `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()`, `close()` destekler
- `classify_error(err)` ve `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): Alt katman hatalarını birleşik hata sınıflarına sınıflandırır

Kaynak kod ve testler [conn](https://github.com/anydb-run/api/tree/main/conn) adresinde.
