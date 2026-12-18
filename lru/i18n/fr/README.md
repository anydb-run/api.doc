# lru

Bibliothèque de cache LRU générique haute performance entièrement implémentée en MoonBit, compatible avec les cibles Native et Wasm-GC.

Conception combinant un tableau d'index statique, des indices de liste doublement chaînée et une liste de recyclage des emplacements libres ; une fois préchauffée, les opérations de lecture, d'écriture et d'éviction s'exécutent en temps constant amorti sans allocation fréquente d'objets nœud ; lors de l'éviction, de la suppression ou de la réduction de capacité d'entrées, les références clé-valeur sont automatiquement vidées pour permettre au GC de les récupérer rapidement.

## Exemples d'utilisation

Importer dans `moon.pkg` :

```moonbit
import {
  "anydb/api/lru",
}
```

Créer un cache de capacité fixe, promouvoir les éléments lors d'un accès réussi et réserver explicitement des emplacements d'éviction :

```moonbit
// Créer un cache avec capacité maximale et y écrire des paires clé-valeur
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Un accès réussi déplace l'élément vers l'extrémité récemment utilisée ; `peek` conserve l'ordre initial
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Avant d'écrire un nouvel élément, il est possible d'évincer au préalable l'élément le moins récemment utilisé pour regrouper les frais de nettoyage externes
let pre_evict = cache.evict_if_full()
```

## Conception et performances

- La couche inférieure utilise des index entiers à la place de pointeurs de tas pour gérer la liste doublement chaînée, réduisant la charge de balayage du GC et améliorant la localité de cache
- La liste des emplacements libres associée à l'index `Map[K, Int]` garantit que `get`, `put` et `remove` sont tous en temps constant
- Fournit `evict_if_full()` et `pop_lru()`, permettant à la couche supérieure (par ex. le cache d'instructions précompilées de PostgreSQL) de regrouper les messages de fermeture d'instructions dans le même aller-retour réseau lors d'une éviction
- Prend en charge l'ajustement dynamique de la capacité en temps d'exécution (`resize`) ainsi qu'un mode de désactivation à capacité nulle

## Description de l'interface

### Construction et interrogation de capacité

- `Lru(capacity)` : construit le cache selon le nombre maximal d'entrées ; une capacité non positive désactive automatiquement le comportement du cache
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)` : interroge ou réduit dynamiquement la capacité ; lorsque le plafond est atteint, renvoie la liste des entrées évincées selon l'ordre LRU

### Opérations de lecture, écriture et éviction

- `get(key)` / `peek(key)` / `contains(key)` : recherche une entrée ; seul `get` met à jour l'ordre de dernière utilisation
- `peek_mru()` / `peek_lru()` : affiche les entrées en tête et en fin sans modifier l'ordre
- `iter()` : parcourt les paires clé-valeur de la plus récemment utilisée à la moins récemment utilisée
- `put(key, val)` / `get_or_insert(key, init)` : écrit ou initialise de manière différée ; en cas de capacité pleine, renvoie l'ancienne paire clé-valeur évincée
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()` : éviction ciblée, suppression d'une seule entrée ou réinitialisation du stockage interne

Code source et tests disponibles sur [lru](https://atomgit.com/anydb/api/tree/main/lru).
