# peer

Күп санлы пир-төгәл яклар өчен гомуми югары куллану мөмкинлеге тоташуларны идарә итү китапханәсе; ул йөкләнешне тигезләү стратегияләрен сайлау, экспоненциаль суыту белән сымсыз өзелүне туктату, ялгыз очыш яңадан тоташуларын берләштерү, чиратлаштырылган хеджлау аша тоташу төзү һәм идемпотентлы, имин хатадан соң күчешне тәэмин итә.

Берничә пир PostgreSQL, Valkey яки теләсә нинди халсыз сервер төененә ия булган сценарийларга тәэриф ителгән; тоташуларны идарә итүне уку-язу иминлеге стратегиясеннән аера: яңадан тоташу һәм кабатлау чакыручы як операциянең идемпотентлы булуын ачыктан-ачык күрсәткәндә (`retry=true`) һәм хатаның сәбәбе транспорт катламының өзелүе булганда гына башкарыла, шул рәвештә язу боерыкларының сиздермичә кабат җибәрелүенә юл куймый.

## Куллану мисалы

`moon.pkg` файлына кертү:

```moonbit
import {
  "anydb/api/peer",
}
```

Күп peerлар исемлеген, тигезләнгән авырлыклы чиратлашу стратегиясен һәм чиратлашкан хеджлау тоткарлануын көйләү:

```moonbit
// Peerлар сатын анализлау (порт ачык күрсәтелмәгәндә default_port кулланыла)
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

// Бары тик уку яки идемпотент гамәлләр өчен генә retry=true кабызу, өзелгәч киләсе peerка күчеп яңадан сорау мөмкинлеге
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Алгоритм һәм җитезлек

- Йөкләнешне тигезләү: `Order` тигез авырлыклы һәм суытусыз төеннәр булганда тиз юл белән сортлауны үтәми; `RoundRobin` тигезләнгән авырлыклы әйләнмә һәм бер төенле константа тиз юлын гамәлгә ашыра, өстенлек дәрәҗәсе буенча югары авырлыклы агымны тигез тарата; `Random` нуль булмаган авырлыклар буенча тупланмалы үрнәк алуга нигезләнә
- Экспоненциаль чигенеп суыту: рәттән уңышсызлыкка очраган peerлар өчен икеләтә артучы суыту вакыты белән читләшү, өске чик `max_cooldown_ms` белән чикләнә, яңадан тоташканнан соң суыту санагы нольгә төшә
- Чиратлашкан хеджлау тоташуы: `hedge_ms` уңай булганда, төп dial хедж чигеннән артып та тоташмаса, запас төенне алдан күтәреп тоташу ярышы башлана, беренче уңышлы булган тоташуны үз өстенә ала һәм әкрен тармакны юкка чыгара
- Берьюлы бер очыш яңадан тоташу: [singleflight](https://github.com/anydb-run/api/tree/main/singleflight) кабат кулланыла, күп корутиннар берьюлы өзелүдән яңадан тоташуны эшләтсә, автомат рәвештә бер үк тоташуга берләштерелә

## Интерфейс тасвирламасы

### Төеннәрне талдау һәм сайлау стратегиясе

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: тиңдәш төеннәрне билгеләү һәм күпләп талдау, IPv4, домен исемнәре һәм `[IPv6]:port` форматларын хуплау
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Хеджлау аша тоташу һәм тоташулар менеджеры

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: тиңдәшләр җыелмасы һәм артка чигенү, хеджлау көйләүләре
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: `PeerSet` сайлау эзлеклелеге буенча эзлекле яки хеджлау рәвешендә параллель шалтырату башлау
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`, `message()` методы бар

## Локаль контейнерларда тестлау

Каталог эчендәге контейнер көйләүләрен кулланып, төеннәрнең эшләмәвен һәм реаль вакытта алыштыруны имитацияләү мөмкин; карагыз: [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
