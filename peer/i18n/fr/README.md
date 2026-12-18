# peer

Bibliothèque de gestion de connexions HA générique pour architectures multi-pairs, offrant le choix de stratégies d'équilibrage de charge, une mise en veille avec backoff exponentiel et disjoncteur, une fusion des reconnectations en single-flight, une création de connexions par hedging croisé, ainsi qu'un basculement en cas de panne garantissant l'idempotence.

Conçue pour les scénarios disposant de multiples pairs PostgreSQL, Valkey ou tout autre nœud de service sans état, elle découple la gestion des connexions des stratégies de sécurité en lecture-écriture : la reconnexion et le renvoi ne s'effectuent que si l'appelant indique explicitement l'idempotence de l'opération (`retry=true`) et que la cause de l'échec est une rupture de la couche de transport, évitant ainsi la relecture silencieuse des instructions d'écriture.

## Exemple d'utilisation

À importer dans `moon.pkg` :

```moonbit
import {
  "anydb/api/peer",
}
```

Configurer la liste des pairs, la stratégie de rotation pondérée lisse et le délai de hedging croisé :

```moonbit
// Analyse des chaînes de pairs (utilise default_port si aucun port n'est explicitement spécifié)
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

// Activer retry=true uniquement pour les opérations en lecture seule ou idempotentes, permettant de basculer vers le pair suivant après une rupture et de réessayer
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algorithmes et performances

- Équilibrage de charge : `Order` prend en charge un chemin rapide ignorant le tri lorsque les poids sont égaux et qu'aucun nœud n'est en veille ; `RoundRobin` implémente une rotation pondérée lisse et un chemin rapide constant pour un seul nœud, répartissant uniformément le trafic à fort poids selon les niveaux de priorité ; `Random` effectue un échantillonnage par cumulation des poids non nuls
- Backoff exponentiel : les pairs en échec consécutif sont évités avec un temps de refroidissement doublant à chaque itération, plafonné par `max_cooldown_ms` ; le compteur de refroidissement est réinitialisé après une reconnexion réussie
- Hedging croisé : lorsque `hedge_ms` est positif, si le dial principal n'a toujours pas établi de connexion après avoir dépassé le seuil de hedging, un nœud de secours est lancé en avance pour concourir ; le premier à réussir prend le relais et annule la branche lente
- Single-flight concurrent : réutilise [singleflight](https://github.com/anydb-run/api/tree/main/singleflight) pour fusionner automatiquement en une seule création de connexion les reconnections déclenchées simultanément par plusieurs coroutines

## Description des interfaces

### Analyse des nœuds et stratégies de sélection

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)` : définissent et analysent en masse les nœuds pairs, prenant en charge les formats IPv4, noms de domaine et `[IPv6]:port`
- `Balance` : `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)` : `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Hedging croisé et gestionnaire de connexions

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)` : ensemble de pairs et configurations de backoff et de hedging
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)` : effectue des dials séquentiels ou concurrents par hedging selon la séquence de sélection de `PeerSet`
- `PeerManager[C]` : `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError` : `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`, avec une méthode `message()`

## Tests en conteneur local

Vous pouvez utiliser la configuration de conteneur du répertoire pour simuler des pannes de nœuds et des basculements en temps réel. Voir [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
