# heap

Tiszta MoonBitben megvalósított általános bináris minimális halom és indexelhető minimális halom könyvtár, külső függőség nélkül, amely egyszerre támogatja a Native, Wasm-GC, Wasm és JS célokat.

A `MinHeap` könnyűsúlyú prioritási sort és lineáris idejű Floyd-féle halomépítést kínál; az `IndexedHeap` generációs- és epoch-ellenőrzéssel ellátott `Handle` segítségével bármely elem logaritmikus idejű törlését és prioritás-frissítését teszi lehetővé, így alkalmas aszinkron időzítők ütemezésére, valamint csatlakozások inaktivitás miatti eltávolítására.

## Használati példa

Importálás a `moon.pkg` fájlban:

```moonbit
import {
  "anydb/api/heap",
}
```

Alapvető minimális halom és dinamikus törlést, illetve módosítást lehetővé tevő indexelhető minimális halom használata:

```moonbit
// Lineáris idejű, helyben végzett halomépítés, majd a legkisebb elem kivezetése
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Az IndexedHeap segítségével kezelhetők olyan feladatkezelők, amelyek prioritása bármikor visszavonható vagy módosítható
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Tervezés és jellemzők

- A le- és felfelé szűrés üreghely-mozgatást alkalmaz, így kevesebb tömbírást végez minden csere alkalmával
- Az `IndexedHeap` szabad cellák veremjén keresztül újrahasznosítja a belső tárhelyet, és az elemek eltávolításakor azonnal törli a hivatkozásokat, hogy a GC vissza tudja gyűjteni őket
- A `Handle` a cella generációját és a törlési epochját is tartalmazza, így az eltávolított vagy kiürített kezelők nem hajthatnak végre téves műveleteket az újonnan beírt elemeken

## Interfészismertető

### Általános minimális halom

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: üres halom létrehozása `Compare` vagy egyéni összehasonlító függvény alapján
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: lineáris idejű halomépítés
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: elem hozzáadása a halomhoz, elem kivezetése, valamint a halom tetejének egyetlen lefelé szűréssel történő cseréje

### Indexelhető minimális halom

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: indexelhető minimális halom létrehozása
- `push(val)`: elem beszúrása; az elemhez tartozó, pozicionálásra alkalmas átlátszatlan `Handle`-t ad vissza
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: a legkisebb elem lekérdezése vagy kivezetése
- `remove(handle)` / `update(handle, val)`: a kezelő alapján logaritmikus idő alatt törli vagy frissíti a csomópontot, majd helyreállítja a halomrendet; ha a kezelő érvényét vesztette, `None` értéket ad vissza
- `length()` / `is_empty()` / `clear()`: az elemek számának lekérdezése, illetve a halom kiürítése és visszaállítása (a régi kezelők érvényétlenekké tétele)

A forráskód és a tesztek itt érhetők el: [heap](https://github.com/anydb-run/api/tree/main/heap).
