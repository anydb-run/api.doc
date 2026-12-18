# heap

Biblioteca universal de montículos binarios mínimos e montículos mínimos indexables, implementada integramente en MoonBit, sen dependencias externas, e compatible cos obxectivos Native, Wasm-GC, Wasm e JS.

`MinHeap` ofrece unha cola de prioridade lixeira e a construción do montículo de Floyd en tempo lineal; `IndexedHeap` permite eliminar calquera elemento e actualizar a súa prioridade en tempo logarítmico mediante `Handle` con verificación por xeracións e épocas, polo que resulta axeitado para a programación de temporizadores asíncronos e a expulsión de conexións inactivas.

## Exemplos de uso

Engádese en `moon.pkg`:

```moonbit
import {
  "anydb/api/heap",
}
```

Uso dun montículo mínimo ordinario e dun montículo mínimo indexable que permite eliminacións e modificacións dinámicas:

```moonbit
// Constrúe o montículo in situ en tempo lineal e extrae o elemento mínimo
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Usa IndexedHeap para xestionar identificadores de tarefas cuxa prioridade se pode cancelar ou axustar en calquera momento
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Deseño e características

- A filtraxe cara abaixo e cara arriba emprega o desprazamento de buratos para reducir o número de escrituras no array por cada intercambio
- `IndexedHeap` reutiliza o almacenamento interno mediante unha pila de espazos baleiros e limpa de inmediato as referencias ao eliminar elementos para que o GC poida recuperalos
- `Handle` inclúe a xeración do espazo e a época de limpeza para evitar que identificadores xa eliminados ou baleiros actúen por erro sobre novas entradas

## Descrición das interfaces

### Montículo mínimo universal

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: crea un montículo baleiro segundo un `Compare` ou un comparador personalizado
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: constrúe o montículo en tempo lineal
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: operacións para engadir elementos, extraelos, consultar o superior, substituír o elemento superior cunha única filtraxe cara abaixo, obter a lonxitude, comprobar se está baleiro e limpalo

### Montículo mínimo indexable

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: crea un montículo mínimo indexable
- `push(val)`: insire un elemento e devolve un `Handle` opaco que permite localizalo
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: consulta ou extrae a entrada mínima
- `remove(handle)` / `update(handle, val)`: elimina ou actualiza o nodo correspondente ao identificador en tempo logarítmico e reordena o montículo; se o identificador xa non é válido, devolve `None`
- `length()` / `is_empty()` / `clear()`: consulta a cantidade de elementos, baleira o montículo e reinícialo (invalidando os identificadores antigos)

O código fonte e as probas atópanse en [heap](https://github.com/anydb-run/api/tree/main/heap).
