# http/bench

Kit de microbenchmarks couvrant les composants de base du protocole HTTP, les pipelines de middleware et le service de pipelining HTTP/1.1, mesurant le temps de traitement de l'analyse des en-têtes de requête, de la distribution du routage et des connexions par pipeline mémoire.

Couvre [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) et [http/h1](https://github.com/anydb-run/api/tree/main/http/h1). Pour une comparaison réelle en TCP loopback, voir [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Mode d'exécution

Exécuter les microbenchmarks HTTP au niveau de la mémoire en mode Native ou Wasm-GC :

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Exécuter en un clic les microbenchmarks Native et Wasm-GC ainsi que le test comparatif en TCP loopback :

```bash
bun ./http/bench/script/run.js
```

## Éléments évalués

- `headers_get_set_64` : opérations de recherche, de définition et de suppression insensibles à la casse sur `Headers`
- `cookie_get_multi_64` : extraction d'un champ spécifié à partir d'un en-tête de requête `Cookie` multi-clés via `@base.cookie_get`
- `router_mw_put_16` : distribution du routage `PUT` par le `Router` à travers la pile de middleware `Cors`, `RealIp` et `TraceLog`
- `h1_pipe_get_20` / `h1_pipe_put_10` : traitement de requêtes `GET` et `PUT` en pipelining HTTP/1.1 par `@h1.serve_conn` sur un pipeline mémoire
