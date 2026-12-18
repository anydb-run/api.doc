# pg

Client PostgreSQL asynchrone entièrement implémenté en MoonBit, basé sur des pipelines partagés et la couche de transport, prenant en charge les cibles Wasm-GC Native et `cloudflare:sockets` de Cloudflare Workers.

Prend en charge l'authentification SCRAM-SHA-256 / MD5 / en clair, le TLS direct et la mise à niveau StartTLS, les requêtes concurrentes sur pipelines, les transactions exclusives avec rollback automatique via `with_tx`, un cache de requêtes précompilées à capacité fixe basé sur `@lru.Lru`, la fusion des précompilations en un seul aller-retour en cas de cache manqué, les canaux de notification asynchrones `LISTEN` / `NOTIFY`, un pool de connexions borné (`Pool`) ainsi que le basculement et la création de connexions de secours entre plusieurs pairs (`PeerClient` et `ReadOnly`).

## Exemples d'utilisation

Importer dans `moon.pkg` :

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Se connecter à une instance PostgreSQL unique via une chaîne de connexion et exécuter des requêtes et des transactions concurrentes :

```moonbit
// Construire la configuration à partir d'une URI et gérer automatiquement la fermeture via with_client
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Réutilisation des pipelines concurrents et réussite du cache de précompilation sur la même connexion
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Transaction exclusive : en cas d'erreur dans la fonction ou d'annulation asynchrone, envoyer ROLLBACK via protect_from_cancel
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Activer le routage haute disponibilité et les réessais en lecture seule pour plusieurs nœuds PostgreSQL pairs :

```moonbit
// Prend en charge l'analyse de chaînes de connexion à plusieurs nœuds séparées par des virgules et la création de connexions de secours
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() encapsule l'interface Executor et
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Les requêtes d'écriture ne sont pas rejouées silencieusement après une déconnexion
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Conception de l'optimisation des performances

- Partage du `Pipeline` [conn](https://github.com/anydb-run/api/tree/main/conn) pour la fusion de micro-lots en duplex (`auto_pipeline` activé par défaut, réglage ou désactivation via `auto_pipeline` et `auto_pipeline_limit`) : les requêtes concurrentes sur une même connexion sont regroupées en micro-lots d'écriture avant envoi ; les réponses sont replacées dans l'ordre séquentiel au sein des coroutines de lecture Leader-Follower
- Annulation de requête hors bande et observabilité : le `Client` enregistre le `BackendKeyData` lors de la poignée de main et peut envoyer un `CancelRequest` via `cancel_query()` pour interrompre les requêtes lentes côté serveur. Prend en charge l'annulation programmée via `cancel_on_timeout` ainsi que l'enregistrement du temps d'exécution SQL grâce au hook `on_query`
- Importation et exportation en flux via `COPY` : synchronisation par canal exclusif pour l'écriture par lots avec `copy_in` et la sortie par callback trame par trame avec `copy_out`, isolant les transactions concurrentes grâce au pool de connexions borné `Pool`
- Caching des instructions précompilées via `@lru.Lru`, décodage des colonnes de résultats binaires et déduplication en vol unique : les SQL de même forme sont fragmentées et mises en cache selon l'OID des paramètres ; lors de la première insertion dans le cache, `result_formats` est précalculé selon `@pg_proto.supports_binary_result`. En cas de miss, les colonnes compatibles avec le décodage binaire natif reçoivent le format binaire, tandis que les types personnalisés via `type_map` ou les colonnes de date/heure conservent le format texte. Lors d'un démarrage à froid concurrent pour une même SQL, les requêtes de précompilation sont fusionnées via `@rt.Waiter` ; lors de l'éviction du cache, les messages `Close(S)` sont regroupés dans un aller-retour unique pour la nouvelle instruction
- Protection de l'état de la transaction : empêche l'envoi de `BEGIN`, `COMMIT` ou `ROLLBACK` nus en dehors de `with_tx` ; en cas d'exception interne à `with_tx` ou d'annulation externe via `@rt.race`, renvoie `ROLLBACK` dans une section non annulable

## Description des interfaces

### Configuration et client autonome

- `Config::from_url(url)` : analyse des chaînes de connexion `postgres://` / `postgresql://`, avec prise en charge de `sslmode` (`prefer` / `allow` définit `tls_optional` et bascule en texte clair si le serveur refuse TLS ; `require` / `verify-*` impose TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` et `auto_pipeline` ; `Config` prend également en charge `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` et la configuration `dialer`
- `Client` : `connect(conf)` ; `connect_with(tr, conf)` ; `with_client(conf, f)` ; `query` ; `query_one` ; `query_scalar` ; `exec` ; `simple_query` ; `with_tx` ; `ping()` ; `copy_in` ; `copy_out` ; `backend_key` ; `cancel_query` ; `auto_pipeline_enabled` ; `flush_count` ; `is_idle()` ; `is_closed()` ; `in_transaction()` ; `transaction_status()` ; `server_parameter(name)` ; `next_notification()` ; `try_next_notification()` ; `take_notices()` ; `set_type_decoder` ; `close()` ; `close_graceful()`
- `Notification` : structure de notification asynchrone contenant `pid`, `channel` et `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)` : pool de connexions asynchrones borné basé sur des sémaphores, prenant en charge `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()` et `close()`, et implémentant `Executor`
- `Executor`, `Tx`, `QueryResult`, `Row` : L'implémetteur de `Executor` n'a besoin de fournir que `query` et `simple_query` ; `query_one` et `exec` disposent d'implémentations par défaut basées sur `query`

### Clients pairs haute disponibilité et types d'erreur

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)` : Réutilise le modèle de configuration d'un nœud unique via `node : Config`, puis combine l'ensemble des nœuds pairs et les paramètres de recul et de contrebalancement pour l'ordonnancement par [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient` : `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly` : Implémente `Executor` pour le routage en lecture seule et fournit `query_scalar`, permettant à la logique de persistance de basculer vers un nœud esclave pair ou vers la même instance maître
- `PgError` : `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed` ; fournit les méthodes `is_transport()` et `message()`

Le codage/décodage du protocole sous-jacent est décrit dans [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Tests en conteneur local

Le répertoire contient un environnement de test PostgreSQL à deux nœuds utilisant SCRAM-SHA-256 ; voir [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Définissez `ANYDB_LIVE_DOCKER=1` et exécutez `moon test --target native pg` pour lancer les tests d'intégration de bout en bout sur une base de données réelle.
