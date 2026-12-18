# heap

Llyfrgell ar gyfer pentyrr isaf deuol cyffredinol a phentyrr isaf ymadferadwy, a gyflawnir yn llwyr mewn MoonBit, heb ddibyniaethau allanol, sy'n cefnogi nodau Native, Wasm-GC, Wasm a JS ar unwaith.

Mae `MinHeap` yn darparu ciw blaenoriaeth ysgafn a chreu pentyrr Floyd mewn amser llinol; mae `IndexedHeap`, drwy `Handle` sy'n cynnwys profion cenedlaeth ac erydiad, yn galluogi dileu ac diweddaru blaenoriaeth ar unrhyw elfen mewn amser logaritmig, sy'n addas ar gyfer amserlennu asynffronol a chael gwared ar gysylltiadau aros.

## Enghraifft o ddefnydd

Yn `moon.pkg`, ymgorfforwch:

```moonbit
import {
  "anydb/api/heap",
}
```

Defnyddiwch bentyrr isaf cyffredin a phentyrr isaf ymadferadwy y gellir ei ddileu a'i diweddaru'n ddynamig:

```moonbit
// Creu pentyrr yn lle mewn amser llinol a thynnu'r elfen fwyaf isaf
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Defnyddiwch IndexedHeap i reoli delweddau tasgau y gellir eu canslo neu eu blaenoriaethu ar unrhyw adeg
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Dyluniad a nodweddion

- Mae sifftio i lawr ac i fyny yn defnyddio symud twll, gan leihau nifer y sgrifennu yn ôl i'r trefniant ar gyfer pob cyfnewid
- Mae `IndexedHeap` yn ail-ddefnyddio'r storio mewnol drwy stac o swyddi gwag, gan glirio'r cyfeiriadau ar unwaith wrth ddileu elfennau er mwyn i'r GC eu hailgylchu
- Mae `Handle` yn cario cenedlaeth y swydd ac erydiad clirio, gan atal delweddau a ddilewyd neu a glirwyd rhag cael eu defnyddio'n anghywir ar erthyglau a ysgrifennwyd yn newydd

## Esboniad o'r rhyngwyneb

### Pentyrr isaf cyffredinol

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: creu pentyrr gwag yn ôl `Compare` neu gymharwr addasedig
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: creu pentyrr mewn amser llinol
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: gweithrediadau i ychwanegu at y pentyrr, tynnu allan, edrych ar y brig, disodli'r brig, a chael hyd, gwirio a yw'n wag, a chlirio

### Pentyrr isaf ymadferadwy

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: creu pentyrr isaf ymadferadwy
- `push(val)`: mewnosod elfen a dychwelyd `Handle` anghlir a all ddod o hyd iddi
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: ymholi neu dynnu allan yr elfen fwyaf isaf
- `remove(handle)` / `update(handle, val)`: dileu neu diweddaru nod yn ôl y ddelwedd mewn amser logaritmig, gan ail-drefnu'r pentyrr; pan fydd y ddelwedd yn anghyfreithlon, dychwelir `None`
- `length()` / `is_empty()` / `clear()`: ymholi'r nifer a chlirio a ailosod (gan wneud delweddau hen yn anghyfreithlon)

Gweler [heap](https://github.com/anydb-run/api/tree/main/heap) am y cod ffynhonnell a'r profion.
