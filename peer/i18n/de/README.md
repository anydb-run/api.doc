# peer

Eine universelle Hochverfügbarkeits-Bibliothek zur Verbindungsverwaltung für Multi-Peer-Szenarien, die die Auswahl von Lastverteilungsstrategien, exponentielles Backoff mit Abkühlung und Circuit Breaking, die Zusammenführung gleichzeitiger Single-Flight-Wiederverbindungen, verschränkten Hedge-Verbindungsaufbau sowie idempotentes und sicheres Failover bietet.

Geeignet für Szenarien mit mehreren gleichberechtigten PostgreSQL-, Valkey- oder beliebigen zustandslosen Serverknoten. Die Verbindungsverwaltung wird von den Strategien für Lese- und Schreibsicherheit entkoppelt: Wiederverbindung und erneuter Versuch erfolgen nur dann, wenn der Aufrufer die Idempotenz der Operation explizit angibt (`retry=true`) und die Fehlerursache eine Trennung der Transportschicht ist, wodurch verhindert wird, dass Schreibbefehle stillschweigend wiederholt werden.

## Anwendungsbeispiel

In `moon.pkg` einbinden:

```moonbit
import {
  "anydb/api/peer",
}
```

Liste der gleichberechtigten Endpunkte, Strategie für geglättetes gewichtetes Round-Robin sowie Verzögerung für verschränktes Hedging konfigurieren:

```moonbit
// Peer-String parsen (wenn kein Port explizit angegeben ist, wird `default_port` verwendet)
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

// `retry=true` nur für Lese- oder idempotente Operationen aktivieren; nach einer Trennung darf auf den nächsten Peer gewechselt und erneut versucht werden
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algorithmen und Leistung

- Lastverteilung: `Order` unterstützt bei gleichem Gewicht und ohne gekühlte Knoten einen schnellen Pfad, der die Sortierung überspringt; `RoundRobin` implementiert geglättetes gewichtetes Round-Robin sowie einen konstant schnellen Pfad für einzelne Knoten und verteilt Traffic mit hohem Gewicht gleichmäßig nach Prioritätsstufen; `Random` basiert auf Stichproben anhand der Kumulierung von Gewichten ungleich null.
- Exponentielles Backoff mit Abkühlung: Bei aufeinanderfolgenden Fehlschlägen eines Peers wird mit verdoppelter Abkühlzeit ausgewichen; die Obergrenze wird durch `max_cooldown_ms` begrenzt. Nach erfolgreicher Wiederverbindung wird der Abkühlzähler zurückgesetzt.
- Verschränkter Hedge-Verbindungsaufbau: Wenn `hedge_ms` positiv ist und der Hauptverbindungsaufbau den Hedge-Schwellenwert überschreitet, ohne eine Verbindung herzustellen, werden vorzeitig Ersatzknoten für einen konkurrierenden Verbindungsaufbau gestartet; der zuerst erfolgreiche übernimmt die Verbindung, während der langsame Zweig abgebrochen wird.
- Gleichzeitige Single-Flight-Wiederverbindung: Nutzt [singleflight](https://github.com/anydb-run/api/tree/main/singleflight); wenn mehrere Koroutinen gleichzeitig eine Wiederverbindung nach einer Trennung auslösen, werden sie automatisch zu einer einzigen Verbindungsaufnahme zusammengeführt.

## Schnittstellenbeschreibung

### Knotenauflösung und Auswahlstrategien

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: Definieren und massenweises Auflösen gleichberechtigter Knoten; unterstützt werden IPv4, Domainnamen sowie das Format `[IPv6]:port`.
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Hedge-Verbindungsaufbau und Verbindungsmanager

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: Sammlung gleichberechtigter Endpunkte sowie Konfiguration für Backoff und Hedging
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: Startet gemäß der Auswahlsequenz des `PeerSet` einen sequenziellen oder einen konkurrierenden parallelen Verbindungsaufbau im Hedge-Modus.
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`; bietet die Methode `message()`.

## Lokale Container-Tests

Mit der Container-Konfiguration im Verzeichnis lassen sich Knotenausfälle und Echtzeit-Umschaltung simulieren; siehe [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
