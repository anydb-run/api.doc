# heap

Heap minimo binario orokor eta heap minimo indizegarriko liburutegia, MoonBit hutsean gauzatua, kanpoko mendekorik gabea, eta Native, Wasm-GC, Wasm eta JS helburuak batera onartzen dituena.

`MinHeap`-ek lehentasu-ilara arina eta denbora linealeko Floyd-en heap-eraikuntza eskaintzen ditu; `IndexedHeap`-ek, berriz, belaunaldi- eta garaikako egiaztapenak dituzten `Handle`-en bidez, edozein elementuren ezabatze eta lehentasun-eguneratze logaritmikoak ahalbidetzen ditu, egokiak denbora-erloju asinkronoen programaziorako eta konexio geldoak kentzeko.

## Erabilera-adibideak

`moon.pkg`-an sartu:

```moonbit
import {
  "anydb/api/heap",
}
```

Erabili heap minimo arrunta eta dinamikoki ezabatu eta aldatu daitezkeen heap indizegarriak:

```moonbit
// Denbora linealean, bere lekuan heap bat eraiki eta elementurik txikiena kendu
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Erabili IndexedHeap edozein unetan bertan behera utzi edo lehentasuna aldatu daitezkeen zereginetarako handleak kudeatzeko
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Diseinua eta ezaugarriak

- Beheranzko eta goranzko filtratzeak hutsunearen mugimendua erabiltzen du, trukatze bakoitzean arrayan egiten diren idazketa-kopurua murrizteko.
- `IndexedHeap`-ek barruko biltegiratzea birabiliz erabiltzen du hutsuneen buztan baten bidez, eta elementuak kentzean erreferentziak berehala garbitzen ditu GCk berreskuratzeko.
- `Handle`-ek slotaren belaunaldia eta garbitze-garaia daramatzate, ezabatutako edo garbitutako handleek berriro idatzitako elementuekin akatsik ez egiteko.

## Interfazeen deskribapena

### Heap minimo orokorra

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: heap huts bat sortzen du `Compare` baten edo konparatzaile pertsonalizatu baten arabera.
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: denbora linealean heap bat sortzen du.
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: heap-ean sartzeko, handik ateratzeko, goiko elementua begiratzeko, goiko elementua ordezteko, luzera eta hutsik dagoen egoera egiaztatzeko, eta heap-a garbitzeko operazioak eskaintzen ditu.

### Heap minimo indizegarria

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: heap indizegarria sortzen du.
- `push(val)`: elementu bat sartzen du eta kokatzeko erabil daitekeen `Handle` gardenagabe bat itzultzen du.
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: elementurik txikiena bilatu edo kendu ahalbidetzen dute.
- `remove(handle)` / `update(handle, val)`: handle baten bidez nodoa denbora logaritmikoan ezabatzen edo eguneratzen dute, eta heap-aren ordena berrantolatzen dute; handlea baliogabetuta badago, `None` itzultzen dute.
- `length()` / `is_empty()` / `clear()`: elementu kopurua egiaztatzeko eta heap-a garbitu eta berrabiarazteko aukerak eskaintzen dute (handle zaharrak baliogabetuz).

Kode-iturria eta probak [heap](https://github.com/anydb-run/api/tree/main/heap) direktorioan daude.
