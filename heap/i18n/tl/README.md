# heap

Isang pangkalahatang binary min-heap at indexed min-heap library na purong ipinatupad sa MoonBit, walang external dependency, at sumusuporta sa mga target na Native, Wasm-GC, Wasm, at JS.

Nagbibigay ang `MinHeap` ng magaan na priority queue at Floyd heap construction sa linear time. Sa pamamagitan ng `Handle` na may henerasyon at epoch validation, sumusuporta naman ang `IndexedHeap` sa logarithmic-time na pagtanggal at pag-update ng priority para sa anumang elemento, na angkop sa asynchronous timer scheduling at pag-e-evict ng idle na koneksyon.

## Mga halimbawa ng paggamit

Isanglupit sa `moon.pkg`:

```moonbit
import {
  "anydb/api/heap",
}
```

Paggamit ng ordinaryong min-heap at ng indexed min-heap na maaaring burahin at baguhin nang dinamiko:

```moonbit
// Bumuo ng heap sa lugar sa linear time at alisin ang pinakamaliit na elemento
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Gamitin ang IndexedHeap para pamahalaan ang mga task handle na maaaring kanselahin o baguhin ang priority anumang oras
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Disenyo at mga katangian

- Ginagamit ng sift-down at sift-up ang paglipat ng butas (hole) upang mabawasan ang bilang ng pagsulat pabalik sa array sa bawat pagpapalitan.
- Pinagmumulan ng `IndexedHeap` ang internal storage sa pamamagitan ng isang stack ng mga libreng slot, at agad na nililinis ang mga reference kapag tinatanggal ang elemento para ma-reclaim ng GC.
- Taglay ng `Handle` ang slot generation at zeroing epoch upang maiwasan ang maling operasyon sa mga bagong isinulat na entry gamit ang isang handle na natanggal na o nabakante na.

## Mga paliwanag sa interface

### Pangkalahatang min-heap

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: Gumawa ng walang lamang heap batay sa `Compare` o sa custom na comparator.
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: Bumuo ng heap sa linear time.
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: Mga operasyon para magdagdag sa heap, mag-alis mula sa heap, at palitan ang top sa pamamagitan ng isang sift-down.

### Indexed min-heap

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: Gumawa ng indexed min-heap.
- `push(val)`: Magpasok ng elemento at ibalik ang isang opaque na `Handle` na maaaring gamitin para mahanap ito.
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: Suriin o alisin ang pinakamaliit na entry.
- `remove(handle)` / `update(handle, val)`: Batay sa handle, tanggalin o i-update ang node sa logarithmic time at ayusin muli ang heap; kung hindi na valid ang handle, magbalik ng `None`.
- `length()` / `is_empty()` / `clear()`: Suriin ang bilang ng elemento at linisin o i-reset ang heap (nagiging sanhi ng pagiging invalid ng mga lumang handle).

Ang source code at mga test ay makikita sa [heap](https://github.com/anydb-run/api/tree/main/heap).
