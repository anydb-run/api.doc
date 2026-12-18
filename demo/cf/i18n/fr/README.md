# demo/cf

Exemple de backend basé sur [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) exécutant des interfaces RPC binaires et de captcha sur Cloudflare Workers Wasm-GC, et sondant des nœuds PostgreSQL et Valkey via `cloudflare:sockets` (sans hébergement de fichiers statiques).

Les requêtes dynamiques passent par un pont de rappel non JSPI vers les coroutines MoonBit, réalisant un routage métier identique à celui de l'entrée native ainsi qu'un basculement de défaillance multi-nœuds.

Pour le débogage frontend (par exemple `Captcha.hix`), exécutez `bun dev` dans `~/rs/any/webc` et utilisez-le conjointement avec `bun demo/cf/dev.js`, qui écoute par défaut le port `18762`.

## Architecture et réutilisation

- Bibliothèque d'adaptation de sondes multi-cibles [demo/db](https://github.com/anydb-run/api/tree/main/demo/db) : encapsule l'analyse de `PG_URL` et `VK_URL` ainsi que la logique de détection multi-nœuds, et est appelée conjointement par cet exemple et [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Colle d'entrée [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt) : à l'initialisation du module, enregistre `@cf_sock.init_cf_sockets()`, `@demo_db.register()` et l'usine de routage, et exporte vers l'hôte `cf_on` et `http_start`
- Point d'entrée du pont de sockets [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js) : sur la base d'un pont HTTP pur, il greffe `cloudflare:sockets`, et [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) transmet directement les requêtes à la couche de pontage
- Scripts communs et aides de test : [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) gère le codage-décodage des trames binaires et l'analyse des identifiants de fonction, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) assemble le répertoire d'exécution de `workerd`, et [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) fournit un service de simulation local

## Optimisation des performances et de la taille

- Instructions SIMD128 intégrées en ligne : [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) active [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) pour les cibles `wasm` et `wasm-gc`, accélérant la recherche d'octets dans les tampons grâce aux instructions vectorielles `@simd`
- Préréglages d'optimisation unifiés : [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) et [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) maintiennent l'ensemble des fonctionnalités prises en charge par Cloudflare Workers, activées par défaut dans [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) et [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js)
- Compromis entre production allégée et débogage : la construction Release active `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` et `--strip-*` pour supprimer les segments de débogage ; la construction Debug utilise `-O1 -g` pour conserver les symboles de débogage, et le script permet de remplacer le niveau d'optimisation via `--opt`
- Optimisation des chaînes en phase de liaison : [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) active `use-js-builtin-string` et `imported-string-constants`, ce qui, combiné à `wasm_esm_integration_builtins`, réduit la taille du pontage des chaînes

## Configuration

- Nom du Worker cible : exportez `CF_NAME` dans `demo/cf/conf/cf/CF.js` en local, ou écrasez-le via la variable d'environnement `CF_WORKER_NAME` ; en l'absence de configuration, le système retombe sur [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- Identifiants de l'interface : exportez `CF_TOKEN` et `CF_ID` dans `~/.config/token/cf.js`
- Détection de la base de données et du cache : définissez `PG_URL` et `VK_URL` dans `demo/cf/conf/cf/env.js` ou via les variables d'environnement, plusieurs nœuds équivalents séparés par des virgules, [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) les reconnaît comme `secret_text` et les télécharge pour liaison

```sh
# Exemple de chaîne de connexion multi-nœuds
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Exécution et déploiement

```sh
# Exécute les tests de bout en bout couvrant demo/native et demo/cf (vérification de SIMD128, RPC, captcha et basculement de défaillance)
bun test ./demo/test.js

# Démarre le service de développement local workerd (écoute par défaut sur http://127.0.0.1:18762)
bun demo/cf/dev.js

# Compiler les artefacts avec les niveaux d'optimisation Debug et Release respectivement
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Emballer avec optimisation, téléverser et déployer sur Cloudflare Workers, puis exécuter la vérification en ligne
bun demo/cf/dist.js
```
