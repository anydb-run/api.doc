# peer

Univerzální knihovna pro správu vysoce dostupných spojení mezi více peer uzly, nabízející volbu strategií vyrovnání zatížení, exponenciální backoff s cooldownem a spouštěním pojistek, samostatné opětovné připojení a slučování, střídavé kompenzační navazování spojení a idempotentní bezpečné přepnutí při selhání.

Vhodná pro scénáře s více peer uzly PostgreSQL, Valkey nebo libovolnými bezstavovými serverovými uzly. Odstraňuje vazbu mezi správou spojení a strategiemi bezpečného čtení a zápisu: opětovné připojení a opakování se provedou pouze tehdy, když volající výslovně označí operaci jako idempotentní (`retry=true`) a příčinou selhání je přerušení transportní vrstvy, čímž se zabrání tichému opětovnému odeslání zápisových příkazů.

## Příklady použití

Importujte do `moon.pkg`:

```moonbit
import {
  "anydb/api/peer",
}
```

Nastavte seznam více peer uzlů, strategii hladkého váženého kolového rozdělování a zpoždění střídavé kompenzace:

```moonbit
// Parsování řetězců peer uzlů (při neuvedení portu se použije default_port)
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

// Retry=true povolte pouze pro operace typu „pouze čtení" nebo idempotentní operace, aby bylo možné po přerušení spojení přejít na další peer uzel a zkusit operaci znovu
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algoritmy a výkon

- Vyrovnání zatížení: `Order` podporuje rychlou cestu bez řazení, když jsou všechny uzly stejně vážené a žádný není v cooldownu; `RoundRobin` implementuje hladké vážené kolové rozdělování a konstantní rychlou cestu pro jednotlivé uzly, přičemž rovnoměrně rozděluje provoz s vysokou vahou podle prioritních úrovní; `Random` provádí vzorkování na základě kumulativních nenulových vah
- Exponenciální backoff s cooldownem: pro opakovaně selhávající peer uzly se používá dvojnásobně se prodlužující doba cooldownu, jejíž horní mez je omezena parametrem `max_cooldown_ms`; po úspěšném opětovném připojení se počítadlo cooldownu vynuluje
- Střídavé kompenzační navazování spojení: je-li `hedge_ms` kladné, hlavní volání spustí předčasně záložní uzel a zahájí soutěž o navázání spojení, pokud po překročení kompenzačního prahu stále neuspěje; uzel, který uspěje jako první, převezme spojení a pomalou větev zruší
- Souběžné samostatné opětovné připojení: využívá [singleflight](https://github.com/anydb-run/api/tree/main/singleflight); když několik koutin současně spustí opětovné připojení po přerušení spojení, automaticky se sloučí do jediného navázání spojení

## Popis rozhraní

### Parsování uzlů a strategie výběru

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: definují a hromadně parsují peer uzly a podporují formáty IPv4, doménových jmen i `[IPv6]:port`
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Kompenzační navazování spojení a správce spojení

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: sada peer uzlů a nastavení backoffu a kompenzace
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: podle `PeerSet` zahajuje volání v pořadí výběru nebo kompenzačně souběžně
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`; poskytuje metodu `message()`

## Lokální testování v kontejnerech

Pomocí konfigurace kontejnerů v daném adresáři lze simulovat výpadek uzlu a přepnutí v reálném čase, viz [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
