# http/bench/tcp

Comparaison de référence du débit du serveur TCP en boucle locale HTTP/1.1 : sous le même test de charge concurrentiel local en boucle, comparaison des performances côté serveur entre la solution maison [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) et la bibliothèque officielle `moonbitlang/core/async/http`.

Pour le micro-benchmark au niveau mémoire, voir [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Mode d'exécution

Ce benchmark ne prend en charge que la cible Native. Il peut être exécuté directement ou produire un rapport comparatif du débit via le script de synthèse :

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Projets évalués

- `tcp_get_c1_300` : requêtes continues `GET /health` sur une seule connexion persistante
- `tcp_get_c16_1600` : requêtes `GET /health` sur plusieurs connexions persistantes en parallèle
- `tcp_put128_c16_1600` : requêtes d'écho `PUT /echo` avec une charge utile de 128 octets, envoyées sur plusieurs connexions persistantes en parallèle
