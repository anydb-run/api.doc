# log

Bibliothèque de journalisation structurée multiplateforme (prenant en charge `native`, `wasm`, `wasm-gc` et `js`), sans dépendance aux paquets internes. Les durées sont systématiquement exprimées en millisecondes avec une décimale (par exemple `ms=0.3`). Elle prend en charge le filtrage par portée de module, élève automatiquement au niveau d’alerte les requêtes et les requêtes de base de données lentes, et s’intègre parfaitement à HTTP, aux RPC `hix`, à PostgreSQL et à Valkey.

## Fonctionnalités principales

- **Sortie sécurisée multiplateforme** : par défaut, `native`/`js` écrivent sur la sortie standard, tandis que `wasm`/`wasm-gc` utilisent une implémentation vide (afin d’éviter d’introduire des importations `spectest`) ; sous Cloudflare Workers, [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) branche automatiquement la journalisation sur les fonctions `console.debug`/`log`/`warn`/`error` de l’hôte.
- **Format de durée unifié (ms, avec une décimale)** : `@exec.now_us()` et `@log.us_to_ms(...)` permettent de mesurer des durées monotones avec une résolution à la microseconde, tandis que `@log.ms` et `format_ms` les convertissent uniformément en valeurs en millisecondes avec une décimale (par exemple `ms=0.3` et `ms=12.0`).
- **Prise en charge de deux formats** : un format `Text` lisible par l’utilisateur (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) et un format `Json` sur une seule ligne (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Niveaux par portée et seuils de lenteur** : prend en charge un `Level` global (`Debug` / `Info` / `Warn` / `Error` / `Off`), un contrôle par portée via `set_scope_level`, ainsi qu’une configuration par `set_slow_ms` ou par variables d’environnement (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Instrumentation automatique de bout en bout** :
  - **HTTP** : `@mw.TraceLog::with_log()` enregistre automatiquement la méthode de requête `[http]` (`GET`/`PUT`/`POST`, etc.), le chemin, la chaîne de requête, le code de statut, `ok`, l'IP client et la durée `ms`.
  - **`hix` RPC** : `@core.RpcConfig::default().with_log()` combiné avec `hix/gen` enregistre automatiquement le nom de la fonction `[rpc]`, l'ID d'appel, les paramètres de requête décodés (`#derive(Debug)`), le statut de la réponse et le code de statut, l'erreur métier, `ok` et la durée `ms`.
  - **PostgreSQL** : `@pg` enregistre automatiquement le nœud `[pg]`, le nom de la base, le SQL, la liste des paramètres, `ok`, l'erreur et la durée `ms`.
  - **Valkey** : `@vk` enregistre automatiquement le nœud `[vk]`, le résumé de la commande ou du pipeline, les paramètres (masquant automatiquement les mots de passe `AUTH` et `HELLO ... AUTH` en `"***"`), `ok`, l'erreur et la durée `ms`.

## Démarrage rapide

```moonbit
// Initialisation dans le code (le niveau par défaut est Off, pour ne pas affecter les tests et les benchmarks)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// Ou initialisation via les variables d'environnement (par exemple LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
