# heap

Bibliothèque universelle de tas binaire minimal et de tas minimal indexé, entièrement implémentée en MoonBit, sans dépendance externe, prenant en charge les cibles Native, Wasm-GC, Wasm et JS.

`MinHeap` fournit une file de priorité légère et une construction de tas en temps linéaire par l'algorithme de Floyd ; `IndexedHeap`, grâce à des `Handle` dotés de vérifications de génération et d'epoch, permet la suppression et la mise à jour de la priorité de n'importe quel élément en temps logarithmique, ce qui le rend adapté à l'ordonnancement de minuteurs asynchrones et à l'éviction des connexions inactives.

## Exemples d'utilisation

À importer dans `moon.pkg` :

```moonbit
import {
  "anydb/api/heap",
}
```

Utilisation d'un tas minimal classique et d'un tas minimal indexé permettant des suppressions et modifications dynamiques :

```moonbit
// Construction du tas sur place en temps linéaire, puis extraction de l'élément minimal
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Utilisation d'IndexedHeap pour gérer des handles de tâches dont la priorité peut être annulée ou ajustée à tout moment
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Conception et fonctionnalités

- La descente et la remontée utilisent le déplacement de trous, ce qui réduit le nombre d'écritures dans le tableau à chaque échange.
- `IndexedHeap` réutilise son stockage interne grâce à une pile de slots libres et vide immédiatement les références lors de la suppression d'un élément afin de permettre leur récupération par le GC.
- `Handle` porte la génération du slot ainsi que l'epoch de réinitialisation, ce qui évite qu'un handle déjà supprimé ou vidé n'agisse par erreur sur une entrée nouvellement écrite.

## Documentation des interfaces

### Tas minimal universel

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)` : crée un tas vide selon `Compare` ou un comparateur personnalisé.
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)` : construction du tas en temps linéaire.
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()` : opérations d'insertion, d'extraction et de remplacement de la racine par une seule descente.

### Tas minimal indexé

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)` : crée un tas minimal indexé.
- `push(val)` : insère un élément et renvoie un `Handle` opaque permettant de le localiser.
- `pop()` / `peek()` / `get(handle)` / `contains(handle)` : interroge ou extrait l'entrée minimale.
- `remove(handle)` / `update(handle, val)` : supprime ou met à jour le nœud correspondant au handle en temps logarithmique et réorganise l'ordre du tas ; renvoie `None` si le handle est invalide.
- `length()` / `is_empty()` / `clear()` : interroge la taille et vide le tas (ce qui invalide les anciens handles).

Le code source et les tests se trouvent dans [heap](https://github.com/anydb-run/api/tree/main/heap).
