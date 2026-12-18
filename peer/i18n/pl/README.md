# peer

Uniwersalna biblioteka do zarządzania połączeniami o wysokiej dostępności dla wielu węzłów peer, oferująca wybór strategii równoważenia obciążenia, wygaszanie z wykładniczym powrotem do normy i wyłączniki awaryjne, ponowne łączenie i scalanie w trybie pojedynczego lotu, naprzemienne połączenia zabezpieczające oraz bezpieczne, idempotentne przełączanie awaryjne.

Stosowana w scenariuszach z wieloma węzłami peer PostgreSQL, Valkey lub dowolnymi bezstanowymi węzłami serwerowymi; oddziela zarządzanie połączeniami od strategii bezpieczeństwa operacji odczytu i zapisu: ponowne łączenie i próby są wykonywane tylko wtedy, gdy wywołujący jawnie zaznaczy operację jako idempotentną (`retry=true`), a przyczyną niepowodzenia było zerwanie warstwy transportowej, co zapobiega cichemu powtarzaniu poleceń zapisu.

## Przykład użycia

Importuj w `moon.pkg`:

```moonbit
import {
  "anydb/api/peer",
}
```

Skonfiguruj listę węzłów peer, strategię wygładzonego ważonego cyklu oraz opóźnienie naprzemiennych połączeń zabezpieczających:

```moonbit
// Parsuj ciągi znaków reprezentujące węzły peer (jeśli port nie jest jawnie określony, używany jest default_port)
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

// Włącz retry=true tylko dla operacji odczytu lub idempotentnych, aby po zerwaniu połączenia przełączyć się na następny węzeł peer i spróbować ponownie
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algorytmy i wydajność

- Równoważenie obciążenia: `Order` obsługuje ścieżkę szybką pomijającą sortowanie przy równych wagach i braku węzłów w fazie wygaszania; `RoundRobin` realizuje wygładzone ważone cykle oraz stałą ścieżkę szybką dla pojedynczego węzła, równomiernie rozkładając ruch o wysokiej wadze według priorytetów; `Random` opiera się na próbkowaniu na podstawie skumulowanych wag niezerowych
- Wygaszanie z wykładniczym powrotem do normy: dla kolejno nieudanych węzłów peer stosuje się czas wygaszania rosnący dwukrotnie, z górną granicą określoną przez `max_cooldown_ms`; po pomyślnym ponownym połączeniu licznik wygaszania jest resetowany
- Naprzemienne połączenia zabezpieczające: gdy `hedge_ms` ma wartość dodatnią, a główne nawiązywanie połączenia przekroczy próg zabezpieczający bez pomyślnego połączenia, wcześniej uruchamiane są zapasowe węzły, aby konkurować o połączenie; ten, który zakończy się sukcesem jako pierwszy, przejmuje połączenie, a wolniejsza gałąź jest anulowana
- Ponowne łączenie w trybie pojedynczego lotu w trybie współbieżnym: wykorzystuje [singleflight](https://github.com/anydb-run/api/tree/main/singleflight); gdy wiele współbieżnych wątków jednocześnie uruchamia ponowne łączenie po zerwaniu połączenia, są one automatycznie łączone w jedno wspólne nawiązywanie połączenia

## Opis interfejsu

### Analiza węzłów i strategie wyboru

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: definiowanie i masowe parsowanie węzłów równorzędnych, obsługujące formaty IPv4, nazw domenowych oraz `[IPv6]:port`
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Hedgingowe łączenie i menedżer połączeń

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: zbiór węzłów równorzędnych oraz konfiguracja odstępu i hedgingu
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: uruchamia sekwencyjne lub równoległe hedgingowe wywoływanie połączeń zgodnie z kolejnością wyboru w `PeerSet`
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`, udostępnia metodę `message()`

## Testy lokalnych kontenerów

Można użyć konfiguracji kontenerów w katalogu do symulowania awarii węzłów i przełączania w czasie rzeczywistym, zobacz [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
