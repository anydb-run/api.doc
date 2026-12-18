# heap

Biblioteca de heaps binaris mínims universals i heaps mínims indexables, implementada íntegrament en MoonBit, sense dependències externes i compatible amb els objectius Native, Wasm-GC, Wasm i JS.

`MinHeap` ofereix una cua de prioritat lleugera i la construcció del heap en temps lineal amb l'algorisme de Floyd; `IndexedHeap` permet suprimir qualsevol element i actualitzar-ne la prioritat en temps logarítmic gràcies a `Handle` amb verificació de generació i època, adequat per a l'agendament de temporitzadors asíncrons i l'expulsió de connexions inactives.

## Exemples d'ús

Inclou-lo a `moon.pkg`:

```moonbit
import {
  "anydb/api/heap",
}
```

Ús d'un heap mínim ordinari i d'un heap mínim indexable que permet suprimir i modificar elements dinàmicament:

```moonbit
// Construeix el heap in situ en temps lineal i extreu l'element mínim
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Utilitza IndexedHeap per gestionar identificadors de tasques que es poden cancel·lar o reordenar en qualsevol moment
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Disseny i característiques

- La filtració cap avall i cap amunt utilitza el desplaçament de forats per reduir el nombre d'escriptures a la matriu en cada intercanvi
- `IndexedHeap` reutilitza l'emmagatzematge intern mitjançant una pila de buits i buida immediatament les referències quan se'n suprimixen elements perquè el GC les pugui recuperar
- `Handle` inclou la generació del buit i l'època de buidatge per evitar que els identificadors ja suprimits o buidats s'utilitzin accidentalment en entrades noves

## Documentació de les interfícies

### Heap mínim universal

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: crea un heap buit segons un `Compare` o un comparador personalitzat
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: construeix el heap en temps lineal
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: operacions per inserir i extreure elements, així com substituir l'element superior mitjançant una única filtració cap avall

### Heap mínim indexable

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: crea un heap mínim indexable
- `push(val)`: insereix un element i retorna un `Handle` opac que es pot utilitzar per localitzar-lo
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: consulta o extreu l'entrada mínima
- `remove(handle)` / `update(handle, val)`: suprema o actualitza el node corresponent a l'identificador en temps logarítmic i reordena el heap; si l'identificador ha caducat, retorna `None`
- `length()` / `is_empty()` / `clear()`: consulta la quantitat d'elements i buida o reinicia el heap (fent que els identificadors antics caduquin)

El codi font i les proves es troben a [heap](https://github.com/anydb-run/api/tree/main/heap).
