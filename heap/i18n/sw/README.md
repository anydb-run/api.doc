# heap

Maktaba ya jumla ya min-heap ya mbinu ya binary na min-heap yenye fahirisi iliyotekelezwa kwa MoonBit pekee, isiyo na utegemezi wa nje, na inayounga mkono malengo ya Native, Wasm-GC, Wasm na JS.

`MinHeap` hutoa folio la upendeleo nyepesi na ujenzi wa heap kwa wakati wa mstari kwa kutumia Floyd; `IndexedHeap` hutoa uwezo wa kufuta na kusasisha upendeleo kwa wakati wa logarithm kwa elementi yoyote kupitia `Handle` yenye uthibitisho wa kizazi na enzi, na inafaa kwa upangaji wa mitaati ya asinkroni na kuondoa viungo visivyotumika.

## Mfano wa matumizi

Ingiza katika `moon.pkg`:

```moonbit
import {
  "anydb/api/heap",
}
```

Kutumia min-heap ya kawaida na min-heap yenye fahirisi inayoweza kufutwa na kurekebishwa kwa wakati halisi:

```moonbit
// Jenga heap mahali pake kwa wakati wa mstari na kutoa elementi ndogo zaidi
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Tumia IndexedHeap kusimamia vinywele vya kazi vinavyoweza kufutwa au kubadilishwa upendeleo wao wakati wowote
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Muundo na sifa

- Uchujaji wa chini na wa juu hutumia uhamishaji wa pengo ili kupunguza idadi ya kuandika tena kwenye array kwa kila ubadilishaji
- `IndexedHeap` hutumia upya hifadhi ya ndani kwa kutumia msururu wa nafasi zisizotumika, na inafuta marejeo mara tu elementi zinapofutwa ili GC ziweze kuzirudisha
- `Handle` huleta kizazi cha nafasi na enzi ya kufutwa ili kuzuia vinywele vilivyofutwa au vilivyotolewa vibae kazi kwenye vipengele vipya vilivyowekwa

## Maelezo ya kiolesura

### Min-heap ya jumla

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: Hujenga heap tupu kwa kutumia `Compare` au kilinganisha kilichobinafsishwa
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: Hujenga heap kwa wakati wa mstari
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: Uendeshaji wa kuongeza heap, kuondoa heap na kubadilisha kilele kwa uchujaji mmoja wa chini

### Min-heap yenye fahirisi

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: Hujenga min-heap yenye fahirisi
- `push(val)`: Huingiza elementi na kurudisha `Handle` isiyo na maana ya moja kwa moja inayoweza kutumiwa kuipata
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: Huchunguza au kutoa kipengele kidogo zaidi
- `remove(handle)` / `update(handle, val)`: Hufuta au husasisha nodi kwa wakati wa logarithm kwa kutumia handle na kurekebisha mpangilio wa heap; inarudisha `None` wakati handle imekwisha kuwa halali
- `length()` / `is_empty()` / `clear()`: Huchunguza idadi na kufuta na kurekebisha (hukifanya vinywele vya zamani viwimbele)

Msimbo chanzo na majaribio vipo katika [heap](https://github.com/anydb-run/api/tree/main/heap).
