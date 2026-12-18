# heap

Leabharlann ghnéithiúil do chruach íosta dhéfhásach agus do chruach íosta in-inntríthe, curtha i gcrích go hiomlán in MoonBit, gan aon spleáchas seachtrach, agus ag tacú le spriocdháileoga Native, Wasm-GC, Wasm agus JS.

Soláthraíonn `MinHeap` ciseal tosaigh éadrom agus tógáil chruach Floyd in am líneach; trí `Handle` a bhfuil deimhniú glúine agus réamhaig aige, cuireann `IndexedHeap` deireadh agus nuashonruithe tosaigh ar aon eilimint in am logartamach ar fáil, rud atá oiriúnach do sceidealú asioncronach tóiméadar agus do dhíbirt nascanna neamhghníomhacha.

## Sampla úsáide

I `moon.pkg`, cuir isteach:

```moonbit
import {
  "anydb/api/heap",
}
```

Úsáid cruach íosta ghnáth agus cruach íosta in-inntríthe ar féidir eilimintí a bhaint agus a nuashonrú go dinimiciúil inti:

```moonbit
// Tóg an chruach in áit in am líneach agus bain an t-eilimint is lú
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Bain úsáid as IndexedHeap chun láimhseálaithe tasc a bhféadfar a chur ar fionraí nó a tosaigh a choigeartú tráth ar bith a bhainistiú
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Dearadh agus gnéithe

- Úsáidtear gluaiseacht bhoilgeog don fhuairú síos agus don fhuairú suas, rud a laghdaíonn líon na scríbhneoireachtaí ar ais chuig an mairidín i ngach malartú
- Athúsáideann `IndexedHeap` a stóráil inmheánach trí stac sliotán neamhghníomhach, agus folaithear na tagairtí láithreach nuair a bhaintear eilimint chun go bhféadfaidh an GC iad a athchúrsáil
- Tugann `Handle` glúin an tsliotáin agus réamh nullaithe leis, chun mí-úsáid eilimintí nua-scríofa a chosc ó láimhseálaithe a ndearnadh deireadh leo nó a ndearnadh folamh iad

## Sonraíocht comhéadain

### Cruach íosta ghnéithiúil

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: cruthaigh cruach fholamh de réir `Compare` nó comparáideora saincheaptha
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: tóg an chruach in am líneach
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: cur isteach, baint amach, agus malartú barr na cruach trí fhuairú aonfhuaraithe amháin

### Cruach íosta in-inntríthe

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: cruthaigh cruach íosta in-inntríthe
- `push(val)`: cuir eilimint isteach agus tabhair ar ais `Handle` doiléir a úsáidtear chun í a aimsiú
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: cuardaigh nó bain an t-eilimint is lú
- `remove(handle)` / `update(handle, val)`: bain nó nuashonraigh an nod de réir an láimhseálaigh in am logartamach agus athshocraigh ord na cruach; má tá an láimhseáil neamhbhailí, tabhair `None` ar ais
- `length()` / `is_empty()` / `clear()`: féach ar an líon agus folaimh nó athshocraigh an chruach (rud a dhéanann na seanchláir neamhbhailí)

Feictear an cód foinse agus na tástálacha in [heap](https://github.com/anydb-run/api/tree/main/heap).
