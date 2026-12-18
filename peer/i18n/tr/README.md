# peer

Genel amaçlı, çoklu eş uç için yüksek kullanılabilirlikte bağlantı yönetimi kütüphanesi; yük dengeleme stratejisi seçimi, üstel geri çekilme ile bekleme ve devre kesme, tekli yeniden bağlanma birleştirme, kesişimli karşılamalı bağlantı kurma ve idempotent güvenli hata devri sağlar.

Birden fazla eş PostgreSQL, Valkey veya herhangi bir durumsuz sunucu düğümüne sahip ortamlarda bağlantı yönetimini okuma/yazma güvenlik politikalarından ayırır: Yalnızca çağırıcı tarafın işlemi açıkça idempotent olarak işaretlediği (`retry=true`) ve hatanın nedeni aktarım katmanındaki bağlantı kopması olduğunda yeniden bağlanma ve yeniden deneme gerçekleştirilir; böylece yazma komutlarının sessizce tekrar oynatılması engellenir.

## Kullanım örneği

`moon.pkg` dosyasına dahil edin:

```moonbit
import {
  "anydb/api/peer",
}
```

Çoklu eş uçlu liste, yumuşak ağırlıklı döngüsel strateji ve kesişimli karşılamalı gecikmeyi yapılandırın:

```moonbit
// Eş uç dizesini ayrıştır (bağlantı noktası açıkça belirtilmemişse default_port kullanılır)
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

// Yalnızca salt okunur veya idempotent işlemler için retry=true etkinleştirin; bağlantı kopması durumunda bir sonraki eş uca geçerek yeniden denemeye izin verin
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algoritmalar ve performans

- Yük dengeleme: `Order`, eşit ağırlıklı ve beklemede olmayan düğüm bulunmadığında hızlı yol olarak sıralamayı atlar; `RoundRobin`, yumuşak ağırlıklı döngüsel yöntemi ve tek düğüm için sabit hızlı yolu uygular, yüksek ağırlıklı trafiği öncelik seviyelerine göre dengeli dağıtır; `Random`, sıfır olmayan ağırlıklar üzerine kümülatif örneklemeye dayanır
- Üstel geri çekilme ile bekleme: Arka arkaya başarısız olan eş uçlar için bekleme süresi ikiye katlanarak artar; bu süre `max_cooldown_ms` ile sınırlandırılır ve yeniden bağlanma başarılı olduktan sonra bekleme sayacı sıfırlanır
- Kesişimli karşılamalı bağlantı kurma: `hedge_ms` pozitif olduğunda, ana çağrı karşılamalı eşiği aşmasına rağmen bağlantı kuramazsa yedek düğümler önceden harekete geçirilerek bağlantı kurma yarışına girilir; ilk başarılı olan bağlantıyı devralır ve yavaş dal iptal edilir
- Eşzamanlı tekli yeniden bağlanma: [singleflight](https://github.com/anydb-run/api/tree/main/singleflight) kütüphanesini yeniden kullanır; birden fazla eşzamanlı rutin aynı anda bağlantı kopması nedeniyle yeniden bağlanma tetiklediğinde, bunlar otomatik olarak tek bir bağlantı kurma işlemi altında birleştirilir

## Arayüz açıklaması

### Düğüm ayrıştırma ve seçim stratejisi

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: Eş düğümleri tanımlar ve toplu olarak ayrıştırır; IPv4, alan adı ve `[IPv6]:port` biçimlerini destekler
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Karşılamalı bağlantı kurma ve bağlantı yöneticisi

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: Eş uçlu kümesi ile geri çekilme ve karşılamalı yapılandırma
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`：`PeerSet`'e göre sıralı başlatma veya hedge'li eşzamanlı arama yapar
- `PeerManager[C]`：`connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`、`acquire()`、`run_with_retry(retry~, is_transport_err, f)`、`reconnect()`、`active_peer()`、`is_closed()`、`close()`
- `PeerError`：`InvalidPeerConfig(String)`、`NoAvailablePeer(String)`、`PeerClosed`，`message()` metodunu sağlar

## Yerel konteyner testi

Dizin içindeki konteyner yapılandırmasını kullanarak düğüm çökmelerini ve gerçek zamanlı geçişleri simüle edebilirsiniz; bkz. [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
