# heap

Leabharlann choitcheann airson heap beag-àirde dàrna agus heap beag-àirde in-dhealbhach, air a cur an gnìomh gu tur ann am MoonBit, gun eisimeileachdan taobh a-muigh, a' toirt taic do chinn-uidhe Native, Wasm-GC, Wasm agus JS.

Tha `MinHeap` a' solarachadh sreath phrìomhachais aotrom agus togail heap Floyd ann an ùine loidhneach; tha `IndexedHeap`, tro `Handle` le dearbhadh ginealaich agus linn, a' toirt taic do dhrùchd agus ùrachadh prìomhachais ann an ùine logartamach airson eileamaid sam bith, agus tha e freagarrach airson rèiteachadh tiomair neo-cho-shioncronach agus dì-chonaltradh ceanglaichean neo-ghnìomhach.

## Eisimpleir cleachdaidh

Cuir a-steach ann am `moon.pkg`:

```moonbit
import {
  "anydb/api/heap",
}
```

Cleachd heap beag-àirde àbhaisteach agus heap beag-àirde in-dhealbhach a ghabhas sguabadh às agus ùrachadh gu dinimigeach:

```moonbit
// Togail heap in-situ ann an ùine loidhneach agus toirt às an eileamaid as lugha
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Cleachd IndexedHeap gus làimhsealaichean ghnìomhan aig a bheil prìomhachas a ghabhas cur às no atharrachadh aig àm sam bith a riaghladh
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Dealbhadh agus feartan

- Cleachdar gluasad boillsgean airson drùchd sìos agus suas, gus an àireamh de sgrìobhaidhean air ais dhan chlàr a lùghdachadh le gach malairt
- Cleachdas `IndexedHeap` stac shlocan fhalamh gus an stòras a-staigh ath-chleachdadh, agus glanaidh e iomraidhean sa bhad nuair a thèid eileamaidean a thoirt às gus an urrainn don GC an cur às
- Tha ginealach an t-sloc agus linn nullachaidh an lùib `Handle`, gus casg a chur air làimhsealaichean a chaidh a sguabadh às no a ghlanadh bho bhith a' dèanamh obrachaidhean air eileamaidean ùra a chaidh a sgrìobhadh a-steach

## Mìneachadh nan eadar-aghaidhean

### Heap beag-àirde coitcheann

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: cruthaich heap falamh a rèir `Compare` no coimeasachaidh a tha an neach-cleachdaidh a' mìneachadh
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: togail heap ann an ùine loidhneach
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: obrachaidhean airson eileamaid a chur a-steach, a thoirt a-mach, agus a' bhogsa as motha a chur an àite le drùchd sìos aon turas

### Heap beag-àirde in-dhealbhach

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: cruthaich heap beag-àirde in-dhealbhach
- `push(val)`: cuir eileamaid a-steach agus till `Handle` neo-shoilleir a ghabhas cleachdadh airson a suidheachadh
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: faigh no toirt às an t-eileamaid as lugha
- `remove(handle)` / `update(handle, val)`: sguab às no ùraich an nod a rèir an làimhsealaiche ann an ùine logartamach agus ath-rèitich òrdugh an heap; ma tha an làimhsealaach air a dhèanamh neo-dhligheach, till `None`
- `length()` / `is_empty()` / `clear()`: faigh an àireamh agus glan no ath-shuidhich (a' dèanamh seann làimhsealaichean neo-dhligheach)

Faic [heap](https://github.com/anydb-run/api/tree/main/heap) airson an còd tùsail agus na deuchainnean.
