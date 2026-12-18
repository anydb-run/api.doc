# bench

Bibliothèque utilitaire de micro-benchmarking de performances partagée entre sous-paquets, fournissant un minuteur adaptatif à médiane, un générateur de données de test déterministes et un outil de formatage des métriques JSON, compatible avec les cibles Native, Wasm, Wasm-GC et JS.

## Exemples d'utilisation

Importer dans `moon.pkg` :

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Mesurer les temps d'exécution des noyaux synchrones et asynchrones à l'aide du minuteur adaptatif à médiane, puis exporter des métriques structurées unifiées :

```moonbit
// Préparer un slice d'entrée déterministe et exécuter le micro-benchmark adaptatif
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Exporter les métriques JSON au format débit en octets
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Description des interfaces

### Minuteur adaptatif à médiane

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)` : calibre le nombre d'itérations via un préchauffage unique ou un budget temporel, et renvoie `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)` : mesure le temps médian en microsecondes par tour pour une charge de travail asynchrone

### Données déterministes et métriques JSON

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)` : génère des séquences d'octets pseudo-aléatoires reproductibles entre les benchmarks
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)` : construit des objets JSON conformes aux résultats standards de benchmarking

Le code source et les tests sont disponibles dans [bench](https://atomgit.com/anydb/api/tree/main/bench).
