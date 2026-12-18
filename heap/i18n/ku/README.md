# heap

Kîtê giştî ya binîna herî biçûk a du-çîşkî û binîna herî biçûk a îndekskirî, bi MoonBit saf ve hatî çêkirin, bêtewerekên bera xerici, û li hember armancên Native, Wasm-GC, Wasm û JS guncav e.

`MinHeap` rêza xwestinî ya sivik û avakirina binîna Floyd di dema xêzikî de peyda dike, `IndexedHeap` bi `Handle` ya bi kontrola nifş û nîhar, jêbirina elementa herî dûr di dema logarîtmîkî de û nûkirina xwestinî piştgiriya dike, guncav e ji bo rêxistandina demjimêrên asînkr û derxistina girêdanên bêkar.

## Mînakên bikaranînê

Di `moon.pkg` de têxin:

```moonbit
import {
  "anydb/api/heap",
}
```

Bikaranîna binîna herî biçûk a saf û binîna herî biçûk a îndekskirî ya ku bi dinamîk bên jêbirin û guherandin:

```moonbit
// Avakirina binîna di cih de di dema xêzikî de û derxistina elementa herî biçûk
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Bikaranîna IndexedHeap ji bo birêvebirina destên karên ku her demê bên betalkirin an xwestinî bên nûkirin
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Dîzan û taybetmendî

- Daxeletina jêrîn û serxûn guherîna valahiyê bikar tîne, hejmara nivîsandina dîsa ya rêxistankî ya her guhezt
- `IndexedHeap` bi pîlê slotên vala ve depoya navxweyî ji nû ve bikar tîne, û dema elementekê tê rakirin, referansê wê yekser vala dike da ku GC wê bide vegerandin
- `Handle` nifşa slotê û serdema sifirkirinê bi xwe re digire, da ku handle-yên hatine rakirin an valakirin li ser nûhatinên hatine nivîsandin operasyona xelet nekin

## Ravekirina arayê

### Heapa herî biçûk a giştî

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: li gorî `Compare` an fonksiyona berawirdkirinê ya kesane, heapa vala diafirîne
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: di dema xêzikî de heapê ava dike
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: ketina heapê, derketina heapê û operasyona yekcarî ya jêr-filtrekirinê û guhertina serê heapê

### Heapa herî biçûk a indeksbar

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`：avakirina heapa herî biçûk a bi indeksan
- `push(val)`：têxistina hêmanan û vegerandina `Handle`-eke nezelal ku dikare ji bo dîtinê were bikaranîn
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`：lêpirsîn an derxistina hêmana herî biçûk
- `remove(handle)` / `update(handle, val)`：li gorî handle di dema logarîtmî de nodean jêbirin an nûvekirin û rêza heapê ji nû ve rêkxistin; dema handle bêbandor bibe `None` vedigerîne
- `length()` / `is_empty()` / `clear()`：pirsîna hejmarê û valakirin û ji nû ve destpêkirin (handleên kevn bêbandor dike)

Ji bo koda çavkanî û ceribandinan, binêre [heap](https://github.com/anydb-run/api/tree/main/heap)。
