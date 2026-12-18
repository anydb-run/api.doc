# heap

Univerzální knihovna binárního minimálního heapu a indexovatelného minimálního heapu implementovaná čistě v MoonBitu, bez externích závislostí, podporující cíle Native, Wasm-GC, Wasm i JS.

`MinHeap` poskytuje lehkou prioritní frontu a konstrukci heapu metodou Floyda za lineární čas. `IndexedHeap` prostřednictvím `Handle` s generacemi a ověřováním epoch umožňuje odebrání libovolného prvku i aktualizaci priority za logaritmický čas, což je vhodné pro plánování asynchronních časovačů a odstraňování nečinných spojení.

## Příklady použití

Importujte do `moon.pkg`:

```moonbit
import {
  "anydb/api/heap",
}
```

Použití běžného minimálního heapu a indexovatelného minimálního heapu s možností dynamického odstraňování a úprav:

```moonbit
// Konstrukce heapu na místě za lineární čas a odebrání nejmenšího prvku
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Správa handleů úloh pomocí IndexedHeap, jejichž priority lze kdykoli zrušit nebo upravit
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Návrh a vlastnosti

- Pro slypání dolů i nahoru se používá přesouvání prázdných míst, čímž se snižuje počet zápisů do pole při každé výměně.
- `IndexedHeap` znovu využívá interní úložiště prostřednictvím zásobníku volných slotů a po odebrání prvku okamžitě vymaže odkazy, aby je mohl GC uvolnit.
- `Handle` obsahuje generaci slotu a epochu vynulování, což zabraňuje nechtěným operacím na nově zapsané položky pomocí již odstraněných nebo vynulovaných handleů.

## Popis rozhraní

### Univerzální minimální heap

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: vytvoří prázdný heap podle `Compare` nebo vlastního komparátoru.
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: konstrukce heapu za lineární čas.
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: vložení do heapu, odebrání z heapu a nahrazení vrcholu jedním slypnutím dolů.

### Indexovatelný minimální heap

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: vytvoří indexovatelný minimální heap.
- `push(val)`: vloží prvek a vrátí neprůhledný `Handle`, který lze použít k jeho lokalizaci.
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: dotaz na nejmenší položku nebo její odebrání.
- `remove(handle)` / `update(handle, val)`: podle handleu odebere nebo aktualizuje uzel za logaritmický čas a přeuspořádá heap; pokud je handle neplatný, vrátí `None`.
- `length()` / `is_empty()` / `clear()`: dotaz na počet prvků a vyprázdnění či reset (staré handley přestanou být platné).

Zdrojový kód a testy najdete v [heap](https://github.com/anydb-run/api/tree/main/heap).
