# heap

Libreria in puro MoonBit per un heap minimo binario generico e un heap minimo indicizzabile, senza dipendenze esterne, compatibile con i target Native, Wasm-GC, Wasm e JS.

`MinHeap` offre una coda di priorità leggera e la costruzione dell'heap in tempo lineare tramite l'algoritmo di Floyd; `IndexedHeap` supporta l'eliminazione e l'aggiornamento della priorità di qualsiasi elemento in tempo logaritmico grazie a `Handle` dotati di generazione e controllo dell'epoca, risultando ideale per la pianificazione di timer asincroni e la rimozione di connessioni inattive.

## Esempio d'uso

Importare in `moon.pkg`:

```moonbit
import {
  "anydb/api/heap",
}
```

Utilizzo di un heap minimo ordinario e di un heap minimo indicizzabile con eliminazioni e modifiche dinamiche:

```moonbit
// Costruzione in-place dell'heap in tempo lineare ed estrazione dell'elemento minimo
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Gestione tramite IndexedHeap di handle per task la cui priorità può essere annullata o modificata in qualsiasi momento
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Progettazione e caratteristiche

- La percolazione verso il basso e verso l'alto utilizza lo spostamento di una "buca", riducendo il numero di scritture nell'array per ogni scambio.
- `IndexedHeap` riutilizza lo storage interno tramite uno stack di slot liberi, svuotando immediatamente i riferimenti al momento della rimozione degli elementi per consentire il garbage collection.
- `Handle` include la generazione dello slot e l'epoca di azzeramento, evitando che handle già eliminati o svuotati vengano erroneamente riutilizzati per nuove voci.

## Descrizione delle interfacce

### Heap minimo generico

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: crea un heap vuoto in base a un `Compare` o a un comparatore personalizzato.
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: costruisce l'heap in tempo lineare.
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: operazioni di inserimento, estrazione e sostituzione della radice tramite una singola percolazione verso il basso.

### Heap minimo indicizzabile

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: crea un heap minimo indicizzabile.
- `push(val)`: inserisce un elemento e restituisce un `Handle` opaco, utilizzabile per localizzarlo.
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: interroga o estrae la voce minima.
- `remove(handle)` / `update(handle, val)`: elimina o aggiorna il nodo corrispondente all'handle in tempo logaritmico, riequilibrando l'heap; restituisce `None` se l'handle non è più valido.
- `length()` / `is_empty()` / `clear()`: restituisce il numero di elementi, verifica se l'heap è vuoto e lo svuota, invalidando gli handle precedenti.

Codice sorgente e test disponibili in [heap](https://github.com/anydb-run/api/tree/main/heap).
