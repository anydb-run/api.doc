# heap

Splošna knjižnica binarnega minimalnega kopa in indeksiranega minimalnega kopa, povsem implementirana v MoonBitu, brez zunanjih odvisnosti, ki podpira tarče Native, Wasm-GC, Wasm in JS.

`MinHeap` zagotavlja lahko čakalno vrsto s prioritetami in linearno izdelavo kopa po Floydu, `IndexedHeap` pa prek `Handle`-ov z generacijskimi in epochovskimi preverjanji omogoča logaritmično brisanje poljubnega elementa ter posodobitev prioritete, kar je primerno za razporejanje asinhronih časovnikov in odstranjevanje neaktivnih povezav.

## Primer uporabe

Vnesite v `moon.pkg`:

```moonbit
import {
  "anydb/api/heap",
}
```

Uporaba običajnega minimalnega kopa in indeksiranega minimalnega kopa z dinamičnim brisanjem in spreminjanjem:

```moonbit
// Linearna izdelava kopa na mestu in odvzem najmanjšega elementa
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Uporaba IndexedHeap za upravljanje ročajev nalog, ki jih je mogoče kadar koli preklicati ali prilagoditi prioriteto
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Zasnova in lastnosti

- Spuščanje in dvigovanje uporabljata premikanje praznine, s čimer zmanjšata število zapisov v polje pri vsaki zamenjavi
- `IndexedHeap` ponovno uporablja notranji pomnilnik prek sklada prostih celic, ob odstranitvi elementa pa nemudoma izbriše referenco, da jo lahko prevzame GC
- `Handle` nosi generacijo celice in epoch izničevanja, da se prepreči napačno operiranje na novo vnesenih elementih s pomočjo že izbrisanih ali izpraznjenih ročajev

## Opis vmesnikov

### Splošni minimalni kop

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: ustvari prazen kop po `Compare` ali poljubnem primerjalniku
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: linearna izdelava kopa
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: vstavljanje, odvzem ter operacija enkratnega spuščanja in zamenjave vrha

### Indeksirani minimalni kop

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: ustvari indeksirani minimalni kop
- `push(val)`: vstavi element in vrne prosojen `Handle`, ki služi za določanje lokacije
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: poizvedba ali odvzem najmanjšega elementa
- `remove(handle)` / `update(handle, val)`: prek ročaja v logaritmičnem času odstrani ali posodobi vozlišče in ponovno uredi kop; če je ročaj neveljaven, vrne `None`
- `length()` / `is_empty()` / `clear()`: poizvedba za število elementov ter počiščenje in ponastavitev (zaradi česar so stari ročaji neveljavni)

Izvorno kodo in teste najdete v [heap](https://github.com/anydb-run/api/tree/main/heap).
