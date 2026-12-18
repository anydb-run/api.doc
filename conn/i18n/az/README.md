# conn

PostgreSQL və Valkey arasında ortaq istifadə olunan aşağı səviyyəli əlaqə mühərriki; tam-dupleks mikro paket birləşdirməsi əsaslı Leader-Follower boru xətləri, açar üzrə tək-uçuş əlaqə keş hovuzu və məhdud semforlu əlaqə hovuzu təmin edir.

Tam-dupleks soket oxu-yazma, asinxron yazma birləşdirməsi, `@rt.pause()` toplu siliş, Leader-Follower cavab dekodlanması və paylanması, paralel ləğvlərdən keçmə və eksklüziv əməliyyat giriş nəzarəti eyni paketdə cəmlənir; beləliklə, yuxarı səviyyə protokol müştəriləri çərçivə parçalanmasına və semantik təbəqəyə diqqət yetirə bilir. Aşağı səviyyə sürüşən axın oxu buferi `ReadBuf` [buf](https://github.com/anydb-run/api/tree/main/buf) kataloqunda yerləşir.

## İstifadə nümunəsi

`moon.pkg` faylına daxil edin:

```moonbit
import {
  "anydb/api/conn",
}
```

Nəqliyyat təbəqəsi və protokol kodlaşdırma/şifrədən çıxarma adapterləri əsasında universal tam-dupleks boru xətti qurun və əlaqə hovuzunda düyün ünvanına görə əlaqələri yenidən istifadə edin:

```moonbit
// Codec vasitəsilə sorğu və cavab çərçivə axını protokollarını uyğunlaşdırın
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Tam-dupleks paralel icra; daxilində qonşu sorğuların yazılışı avtomatik mikro paketlər şəklində birlə
let reply = pipe.execute(wire_bytes, req)

// Ünvana görə bağlantıları keşdə saxla, paralel ilk bağlantılar avtomatik olaraq tək-keçid birləşdirilir
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Dizayn və performans

- Mikrosəth yazma birləşdirməsi: Yazma qarşılıqlı istisna qapısı daxilində göndərilmə çərçivələri əvvəlcə keşdə saxlanır və `@rt.pause()` vasitəsilə cari mikro tapşırıq planlaşdırma dilimi buraxılır; eyni dövrdə paralel korutinaların təqdim etdiyi mesajlar vahid yazma əməliyyatında birləşdirilir. Yuxarı hədd `WRITE_COALESCE_LIMIT` ilə məhdudlaşdırılır, bu da sistem çağırışlarını və ucluq zamanı qarşılıqlı əlaqələri azaldır
- Leader-Follower oxuma yığılması: Eyni anda yalnız bir lider korutina ötürmə axınını oxuyur, məlumatları növbə başındakı sorğuya ardıcıl şəkildə təhvil verir və ya ləğv olunmuş sorğuları keçir; tamamlanmadan və ya çıxışdan əvvəl növbəti gözləyən korutinanı oyandır, beləliklə oxucular arasında paralel mübarizə və boru xəttinin yerdəyişməsinin qarşısı alınır
- Əməliyyat üçün müstəsna qapı: `with_exclusive` əməliyyat və ya toplu əməliyyat yığılanadək sonrakı adi paralel sorğuları bloklayır, digər korutinaların yazılarının əməliyyat axınına qarışmasının qarşısını alır

## Arayüz izahatı

### Protokol adapteri və tam-dupleks boru xətti

- `Codec[Req, Resp]` və `StepResult[Resp]`: `feed`, `step` və `on_fatal` vasitəsilə parçalı ikili girişlə sorğunun tamamlandığının müəyyənləşdirilməsi bir-birindən ayrılır; `StepResult` tərkibinə `NeedMore`, `Done(Resp)` və `Failed(Error)` daxildir
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: Tam-dupleks bağlantı boru xətti yaradır
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: Bayt dilimini təqdim edir və ya birbaşa ortaq `@buf.ByteBuf`-a yazır, sonra cavabı gözləyir
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: Müstəsna əməliyyat qapısı, çərçivələri addım-addım çəkib göndərmə və yazma növbəsinin boşalmasını gözləmə
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: Boru xəttinin vəziyyətinin yoxlanılması və nasazlıq zamanı yığılma

### Bağlantı hovuzu və xəta təsnifatı

- `Pool(is_closed~, close_conn~, closed_error~)`: Açar əsasında tək-keçid yenidən istifadə olunan bağlantı hovuzu; `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()` və `length()` metodlarını təqdim edir
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: Semfor əsasında işlənən, məhdud ölçülü borc-qaytarma bağlantı hovuzu; qaytarılan bağlantıların sağlamlıq yoxlanmasını dəstəkləyir, eləcə də `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()` və `close()` funksiyaları mövcuddur
- `classify_error(err)` və `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): Aşağı səviyyəli xətaları vahid xəta kateqoriyalarına təsnif edir

Mənbə kodu və testlər [conn](https://github.com/anydb-run/api/tree/main/conn) bölməsindədir.
