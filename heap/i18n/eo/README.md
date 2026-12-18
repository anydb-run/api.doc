# heap

Ĝenerala binara minimuma staka biblioteko kaj indeksebla minimuma staka biblioteko, plene realigitaj per MoonBit, sen eksteraj dependecoj, kaj subtenantaj la celo Native, Wasm-GC, Wasm kaj JS.

`MinHeap` ofertas malpezan prioritatan vicon kaj linearteman Floyd-an stakkonstruadon; `IndexedHeap` per `Handle`-oj kun generaciaj kaj epokaj kontrolaj mekanismoj subtenas logaritman forigon kaj prioritatan ĝisdatigon de ajna elemento, taŭge por asinkrona tempigado kaj forigo de senaktivaj konektoj.

## Ekzemploj de uzo

Enkonduku en `moon.pkg`:

```moonbit
import {
  "anydb/api/heap",
}
```

Uzu ordinaran minimuman stakon kaj indekseblan minimuman stakon, kies elementojn oni povas dinamike forigi kaj modifi:

```moonbit
// Lineartempa konstruado de stako surloke kaj eltiro de la minimuma elemento
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Uzu IndexedHeap por administri taskajn tenilojn, kies prioritatoj povas esti iam ajn nuligitaj aŭ ŝanĝitaj
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Dezajno kaj ecoj

- La malsupren- kaj supren-flustradoj uzas movadon de kavo, tiel reduktante la nombron da skriboj en la aron ĉe ĉiu interŝanĝo
- `IndexedHeap` reuzas internan memoron per stako de liberaj spacoj kaj tuj malplenigas la referencojn kiam elementoj estas forigitaj, por ke la GC povu ilin reakiri
- `Handle` portas la generacion de la spaco kaj la nuligan epokon, por eviti, ke forigitaj aŭ malplenigitaj teniloj erare operacu sur nove skribitaj eniroj

## Interfaca priskribo

### Ĝenerala minimuma stako

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: kreas malplenan stakon laŭ `Compare` aŭ uzantaĵa komparilo
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: konstruas stakon en lineara tempo
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: operacioj por enmeti en la stakon, eltiri el ĝi, rigardi la supran elementon, anstataŭigi la supran elementon per unu malsupren-flustrado, kontroli la longon, ĉu ĝi estas malplena, kaj malpleni ĝin

### Indeksebla minimuma stako

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: kreas indekseblan minimuman stakon
- `push(val)`: enmetas elementon kaj returnas nevideblan `Handle`, kiun oni povas uzi por lokigi ĝin
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: serĉas aŭ eltiras la minimuman eniron
- `remove(handle)` / `update(handle, val)`: laŭ la tenilo forigas aŭ ĝisdatigas la nodon en logaritma tempo kaj reordigas la stakon; se la tenilo malvalidiĝis, returnas `None`
- `length()` / `is_empty()` / `clear()`: kontrolas la nombron de elementoj, malplenas kaj resetas la stakon (kio malvalidigas malnovajn tenilojn)

La fontkodo kaj testoj troviĝas en [heap](https://github.com/anydb-run/api/tree/main/heap).
