# lb

Bibliothèque d'algorithmes d'équilibrage de charge et de backoff exponentiel, implémentée en MoonBit pur, sans dépendance externe, compatible avec les cibles Native, Wasm-GC, Wasm et JS.

Extrait les algorithmes de round-robin pondéré lissé, de mélange aléatoire uniforme et pondéré, ainsi que de backoff exponentiel tronqué avec jitter, sans dépendance à l'horloge système ni à une source d'aléa, facilitant les tests unitaires déterministes et la réutilisation interplateformes.

## Exemples d'utilisation

Importer dans `moon.pkg` :

```moonbit
import {
  "anydb/api/lb",
}
```

Configurer le backoff exponentiel et le planificateur de round-robin pondéré lissé :

```moonbit
// Calcule le délai de reconnexion pour la tentative attempt, plafonné à la borne supérieure et appliquant la stratégie de jitter
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Crée un planificateur de round-robin pondéré lissé selon les poids
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Calcule in situ l'ordre de basculement pour la tranche de nœuds candidats
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algorithmes et caractéristiques

- `Swrr` emprunte le chemin rapide de sondage à curseur en temps constant lorsque tous les poids de nœuds sont égaux ; en cas de poids inégaux, il préserve une distribution lissée pour éviter les pics consécutifs sur les nœuds à fort poids
- `Swrr::order_subset`, `uniform_shuffle` et `weighted_shuffle` prennent tous en charge le réordonnancement in situ sur un intervalle d'indices, sans allocation supplémentaire de tranches
- `Backoff::delay_ms` utilise des opérations bit à bit pour tronquer la borne supérieure et l'arithmétique `Int64` pour prévenir les débordements de décalage, prenant en charge les modes de jitter `None`, `Full` et `Equal`

## Description des interfaces

### Backoff exponentiel tronqué

- `Jitter` : énumération des modes de jitter (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)` : construit la configuration et calcule le délai de backoff en millisecondes

### Round-robin pondéré lissé et mélange

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()` : construction et réinitialisation de l'état du planificateur
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)` : sélectionne le nœud suivant ou établit la séquence de priorité pour la tranche de candidats
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)` : mélange sans remise, uniforme et pondéré

### Types d'erreurs

- `LbError` : inclut `InvalidBackoff` et `InvalidWeights`, et fournit la méthode `message()`

Code source et tests disponibles dans [lb](https://github.com/anydb-run/api/tree/main/lb).
