# peer

Çoxsaylı peer uclarına yönəlmiş universal yüksək mövcudluqlu bağlantı idarəetmə kitabxanası; yük balanslaşdırma strategiyalarının seçimi, eksponensial geri çəkilmə və soyutma ilə nasazlıq kəsicisi, tək uçurda yenidən qoşulma və birləşdirmə, növbələşdirilmiş hedcinq əsasında bağlantı quruluşu, eləcə də idempotent və təhlükəsiz nasazlıqdan keçid təmin edir.

Çoxsaylı peer PostgreSQL, Valkey və ya istənilən vəziyyətsiz server düyününün olduğu ssenarilərə uyğundur və bağlantı idarəetməsini oxu-yazma təhlükəsizliyi strategiyasından ayırır: yenidən qoşulma və təkrar cəhd yalnız çağırıcı əməliyyatın idempotent olduğunu açıq şəkildə bildirdikdə (`retry=true`) və nasazlığın səbəbi nəqliyyat təbəqəsində bağlantının kəsilməsi olduqda həyata keçirilir; bununla da yazma əmrlərinin səssizcə təkrar göndərilməsinin qarşısı alınır.

## İstifadə nümunəsi

`moon.pkg` faylına daxil edin:

```moonbit
import {
  "anydb/api/peer",
}
```

Çoxsaylı peer siyahısını, hamar çəkili dövrvi seçim strategiyasını və növbələşdirilmiş hedcinq gecikməsini konfiqurasiya edin:

```moonbit
// Peer strukturlarını ayırın (port açıq şəkildə göstərilmədikdə `default_port` istifadə olunur)
let p1 = @peer.Peer::parse("10.0.0.1:6379", default_port=6379, weight=2)
let p2 = @peer.Peer::parse("10.0.0.2", default_port=6379, weight=1)

let conf = @peer.PeerConfig(
  [p1, p2],
  balance=@peer.Balance::RoundRobin,
  hedge_ms=50,
)
let mgr = @peer.PeerManager::connect(
  conf,
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  peer => open_backend(peer),
)
defer mgr.close()

// Yalnız oxu və ya idempotent əməliyyatlarda `retry=true` aktivləşdirin; bu, bağlantı kəsiləndən sonra növbəti peerə keçərək yenidən cəhd etməyə imkan verir
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Alqoritmlər və performans

- Yük balanslaşdırması: `Order` eyni çəkili və soyutma dövründə olmayan düyünlərdə sıralamadan sürətli yolla yayınmağı dəstəkləyir; `RoundRobin` hamar çəkili dövrvi seçimi və bir düyünlü sabit sürətli yolu həyata keçirərək yüksək çəkili trafiki üstünlük səviyyələrinə görə bərabər şəkildə paylayır; `Random` sıfırdan fərqli çəkilərin yığılmasına əsaslanan nümunə götürməni tətbiq edir
- Eksponensial geri çəkilmə və soyutma: ardıcıl uğursuzluğa uğramış peerlər ikiqat artan soyutma müddəti ilə müvəqqəti kənarlaşdırılır; bu müddət `max_cooldown_ms` ilə məhdudlaşdırılır və yenidən qoşulma uğurlu olduqda soyutma sayacı sıfırlanır
- Növbələşdirilmiş hedcinq əsasında bağlantı quruluşu: `hedge_ms` müsbət olduqda, əsas bağlantı cəhdi hedcinq həddini aşdığında hələ bağlantı qura bilmədikdə, ehtiyat düyün əvvəlcədən işə salınaraq rəqabətə buraxılır; ilk uğur qazanan bağlantını öz üzərinə götürür və yavaş qolu ləğv edir
- Paralel tək uçurda yenidən qoşulma: [singleflight](https://github.com/anydb-run/api/tree/main/singleflight) modulu yenidən istifadə olunur; bir neçə korutina eyni vaxtda bağlantı kəsilməsi səbəbindən yenidən qoşulma başlatsa, bunlar avtomatik olaraq vahid bağlantı quruluşuna birləşdirilir

## Arayüz izahatı

### Düyün ayırma və seçim strategiy

- `Peer(host, port, weight?, priority?)`、`Peer::parse(raw, default_port~, weight?, priority?)`、`Peer::parse_many(raws, default_port~, weight?, priority?)`：Eyni səviyyəli düyünlərin təyini və toplu təhlili; IPv4, domen adları və `[IPv6]:port` formatlarını dəstəkləyir
- `Balance`：`Order`、`Random`、`RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`：`select()`、`at(idx)` / `get(idx)`、`length()`、`mark_fail(idx)`、`mark_ok(idx)`

### Hedcinq bağlantı qurulumu və bağlantı meneceri

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`：Eyni səviyyəli tərəflər dəsti, geri çəkilmə və hedcinq konfiqurasiyası
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`：`PeerSet` əsaslı seçilən ardıcıllıqla ardıcıl və ya hedcinq ilə paralel bağlantı başlatmaq
- `PeerManager[C]`：`connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`、`acquire()`、`run_with_retry(retry~, is_transport_err, f)`、`reconnect()`、`active_peer()`、`is_closed()`、`close()`
- `PeerError`：`InvalidPeerConfig(String)`、`NoAvailablePeer(String)`、`PeerClosed`，`message()` metodu təqdim olunur

## Lokal konteyner sınağı

Kataloqdakı konteyner konfiqurasiyalarından istifadə edərək düyün qəzasını və real vaxt rejimində keçidi simulyasiya etmək olar, bax: [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
