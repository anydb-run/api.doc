# conn

Moteur de connexion sous-jacent partagé entre PostgreSQL et Valkey, offrant un pipeline Leader-Follower full-duplex avec fusion de micro-lots, un pool de connexions en cache à basculement unique par clé et un pool de connexions à sémaphore borné.

Regroupe dans un même paquet la lecture/écriture full-duplex sur socket, la fusion asynchrone des écritures, l'écriture par lots via `@rt.pause()`, le décodage et la distribution des réponses Leader-Follower, le saut des annulations concurrentes et le verrouillage exclusif des transactions. Le client de protocole de niveau supérieur se concentre ainsi sur l'analyse des trames et la couche sémantique. Le tampon de lecture glissant sous-jacent `ReadBuf` se trouve dans [buf](https://github.com/anydb-run/api/tree/main/buf).

## Exemples d'utilisation

Importer dans `moon.pkg` :

```moonbit
import {
  "anydb/api/conn",
}
```

Construire un pipeline full-duplex générique à partir de la couche de transport et d'un adaptateur de codage/décodage du protocole, puis réutiliser les connexions dans le pool en fonction de l'adresse du nœud :

```moonbit
// Adapter les flux de trames de requête et de réponse via Codec
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Exécution concurrente full-duplex ; fusion automatique en micro-lots des écritures de requêtes adjacentes
let reply = pipe.execute(wire_bytes, req)

// Mise en cache des connexions par adresse ; fusion automatique en basculement unique des premières connexions concurrentes
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Conception et performances

- Fusion de micro-lots d'écriture : sous le verrou d'exclusion mutuelle d'écriture, les trames prêtes à être envoyées sont d'abord mises en cache, puis `@rt.pause()` cède le quantum de planification de la micro-tâche actuelle. Les messages soumis par les coroutines concurrentes de la même passe sont concaténés en une seule écriture, dont la taille est limitée par `WRITE_COALESCE_LIMIT`, réduisant ainsi les appels système et les allers-retours avec le temps d'exécution en périphérie
- Convergence de la lecture Leader-Follower : à chaque instant, une seule coroutine leader lit le flux de transport et transmet les données successivement à la requête en tête de file ou saute les requêtes déjà annulées. Avant de terminer ou de quitter, elle réveille la coroutine suivante en attente, évitant ainsi la contention entre lecteurs et le désalignement du pipeline
- Verrouillage exclusif des transactions : `with_exclusive` bloque les requêtes concurrentes ordinaires ultérieures jusqu'à ce que la transaction ou l'opération par lots se stabilise, empêchant les écritures d'autres coroutines de se mélanger au flux transactionnel

## Documentation des interfaces

### Adaptateurs de protocole et pipeline full-duplex

- `Codec[Req, Resp]` et `StepResult[Resp]` : découplent l'entrée binaire fragmentée et la détermination de l'achèvement d'une requête via `feed`, `step` et `on_fatal` ; `StepResult` inclut `NeedMore`, `Done(Resp)` et `Failed(Error)`
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)` : crée un pipeline de connexion full-duplex
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)` : soumet un slice d'octets ou écrit directement dans le `@buf.ByteBuf` partagé, puis attend la réponse
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)` : verrouillage exclusif des transactions, extraction et envoi d'une seule étape de trames, et attente de la disponibilité de la file d'écriture
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()` : interrogation de l'état du pipeline et récupération après défaillance

### Pool de connexions et classification des erreurs

- `Pool(is_closed~, close_conn~, closed_error~)` : pool de connexions à réutilisation par basculement unique sur clé, proposant `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()` et `length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)` : pool de connexions borné basé sur un sémaphore, prenant en charge la vérification de santé au retour et les méthodes `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()` et `close()`
- `classify_error(err)` et `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`) : classent les erreurs sous-jacentes en catégories d'erreurs unifiées

Le code source et les tests se trouvent dans [conn](https://github.com/anydb-run/api/tree/main/conn).
