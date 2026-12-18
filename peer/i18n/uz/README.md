# peer

Koʻp peer'lar uchun umumiy yuqori mavjudlikdagi ulanishlarni boshqarish kutubxonasi boʻlib, yuklamani muvozanatlash strategiyasini tanlash, eksponensial orqaga chekinish bilan sovutish va zanjirni uzish, yagona parvozda qayta ulanishlarni birlashtirish, navbatma-navbat xedjlash orqali ulanish qurish hamda idempotent xavfsiz zaxiraga oʻtkazishni taqdim etadi.

Bir nechta peer PostgreSQL, Valkey yoki ixtiyoriy holatni saqlamaydigan server tugunlariga ega stsenariylar uchun mos boʻlib, ulanishlarni boshqarishni oʻqish-yozish xavfsizlik siyosatidan ajratadi: faqat chaqiruvchi amalning idempotentligini aniq koʻrsatganida (``retry=true``) va nosozlik sababi transport qatlamining uzilishi boʻlganda qayta ulanish va qayta urinish amalga oshiriladi, shu bilan yozish buyruqlarining jimgina qayta ijro etilishining oldi olinadi.

## Foydalanish misoli

`moon.pkg` faylida import qiling:

```moonbit
import {
  "anydb/api/peer",
}
```

Koʻp peer'lar roʻyxatini, silliq vaznli aylanma soʻrov strategiyasini va navbatma-navbat xedjlash kechikishini sozlang:

```moonbit
// Peer satrini tahlil qilish (port aniq koʻrsatilmaganda default_port ishlatiladi)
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

// retry=true ni faqat o‘qishga mo‘ljallangan yoki idempotent operatsiyalar uchun yoqing; bu uzilishdan so‘ng keyingi tengdosh tugunga o‘tib qayta urinishga imkon beradi
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algoritmlar va unumdorlik

- Yukni muvozanatlash: `Order` vaznlar teng va sovitilayotgan tugunlar yo‘q bo‘lganda tezkor yo‘l orqali saralashni o‘tkazib yuborishni qo‘llab-quvvatlaydi; `RoundRobin` silliq vaznli navbat bilan taqsimlashni hamda bitta tugun uchun doimiy vaqtdagi tezkor yo‘lni amalga oshiradi, yuqori vaznli trafikni ustuvorlik darajalari bo‘yicha bir tekis tarqatadi; `Random` nol bo‘lmagan vaznlarning yig‘indisi asosida tanlab oladi
- Eksponensial kechikishli sovitish: ketma-ket muvaffaqiyatsizlikka uchragan tengdosh tugunlar ikki barobarga o‘sib boruvchi sovitish vaqti davomida chetlab o‘tiladi, yuqori chegara `max_cooldown_ms` bilan cheklanadi, qayta ulanish muvaffaqiyatli bo‘lgach sovitish hisoblagichi nolga tushiriladi
- Ulanishni o‘zaro xedjlash orqali o‘rnatish: `hedge_ms` musbat bo‘lganda, asosiy ulanish urinishi xedj chegarasidan oshib, hali ulanish o‘rnatilmagan bo‘lsa, zaxira tugunlar oldindan ishga tushirilib ulanish o‘rnatish uchun bellashadi; birinchi muvaffaqiyatli bo‘lgani ulanishni o‘z zimmasiga oladi va sekin tarmoq bekor qilinadi
- Parallel qayta ulanishlarni birlashtirish: [singleflight](https://github.com/anydb-run/api/tree/main/singleflight) qayta ishlatiladi, bir nechta gorutina uzilishdan keyingi qayta ulanishni bir vaqtda ishga tushirsa, ular avtomatik ravishda bitta ulanish o‘rnatishga birlashtiriladi

## Interfeys tavsifi

### Tugunlarni tahlil qilish va tanlash strategiyasi

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: teng tugunlarni aniqlash va ommaviy tahlil qilish, IPv4, domen nomlari va `[IPv6]:port` formatini qo'llab-quvvatlaydi
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Xedj ulanishini o'rnatish va ulanish menejeri

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: peer to'plami, backoff va hedging konfiguratsiyasi
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: `PeerSet` tanlash ketma-ketligi bo'yicha ketma-ket yoki xedj orqali parallel ulanishni boshlaydi
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`, `message()` metodini taqdim etadi

## Mahalliy konteyner testi

Katalogdagi konteyner konfiguratsiyasidan foydalanib tugun ishdan chiqishi va real vaqtda almashtirishni simulyatsiya qilish mumkin, qarang: [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
