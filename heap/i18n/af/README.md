# heap

’n Universele binêre minimumheap- en indekseerbare minimumheap-biblioteek, volledig in MoonBit geïmplementeer, sonder eksterne afhanklikhede, en ondersteun terselfdertyd Native-, Wasm-GC-, Wasm- en JS-doelwitte.

`MinHeap` bied ’n ligte prioritêrewag en Floyd-heapkonstruksie in lineêre tyd; `IndexedHeap` ondersteun deur middel van `Handle`-instellings met generasie- en era-verifikasie logaritmiese tyd-verwydering en prioriteitsopdatering van enige element, en is geskik vir asinchrone tydstellerafhandeling en die verwydering van inaktiewe verbindings.

## Gebruiksvoorbeeld

Voeg dit in `moon.pkg` in:

```moonbit
import {
  "anydb/api/heap",
}
```

Gebruik ’n gewone minimumheap en ’n indekseerbare minimumheap wat dinamies verwyder en gewysig kan word:

```moonbit
// Konstrueer die heap ter plekke in lineêre tyd en haal die kleinste element uit
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Gebruik IndexedHeap om taakhanterings te bestuur waarvan die prioriteit enige tyd gekanselleer of aangepas kan word
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Ontwerp en kenmerke

- Die afwaartse en opwaartse herbalansering gebruik die verskuiwing van leë gate om die aantal skryfoperasies na die skikking by elke ruil te verminder
- `IndexedHeap` hergebruik interne berging deur middel van ’n stakel vir leë gate, en maak verwysings onmiddellik leeg wanneer elemente verwyder word sodat GC dit kan terugwin
- `Handle` dra die slotgenerasie en die era waarin dit leeggemaak is, om te voorkom dat reeds verwyderde of leeggemaakte hanterings per ongeluk op nuut geskrewe inskrywings toegepas word

## Opsomming van die koppelvlak

### Universele minimumheap

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: skep ’n leë heap volgens `Compare` of ’n pasgemaakte vergelyker
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: konstrueer die heap in lineêre tyd
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: voeg elemente by die heap, haal elemente uit, en vervang die top met ’n enkele afwaartse herbalansering

### Indekseerbare minimumheap

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: skep ’n indekseerbare minimumheap
- `push(val)`: voeg ’n element in en gee ’n onduidelike `Handle` terug wat gebruik kan word om dit te lokaliseer
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: vra die kleinste inskrywing op of haal dit uit
- `remove(handle)` / `update(handle, val)`: verwyder of werk die knoop volgens die handle binne logaritmiese tyd op en herbalanseer die heap; as die handle ongeldig is, word `None` teruggegee
- `length()` / `is_empty()` / `clear()`: vra die aantal elemente op en maak die heap leeg en herstel dit (waarvolgens ou hanterings ongeldig word)

Die bronkode en toetsprogramme is beskikbaar by [heap](https://github.com/anydb-run/api/tree/main/heap).
