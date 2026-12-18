# heap

Een universele binaire minimumheap- en indexeerbare minimumheap-bibliotheek, volledig geïmplementeerd in MoonBit, zonder externe afhankelijkheden, met ondersteuning voor de doelen Native, Wasm-GC, Wasm en JS.

`MinHeap` biedt een lichte prioriteitswachtrij en Floyd's heap-constructie in lineaire tijd; `IndexedHeap` ondersteunt via `Handle`-objecten met generatie- en epoch-validatie het verwijderen en bijwerken van de prioriteit van willekeurige elementen in logaritmische tijd, geschikt voor asynchrone timerplanning en het verwijderen van inactieve verbindingen

## Gebruiksvoorbeelden

Importeer in `moon.pkg`:

```moonbit
import {
  "anydb/api/heap",
}
```

Gebruik een gewone minimumheap en een indexeerbare minimumheap die dynamisch kan worden gewijzigd:

```moonbit
// Heap in-place construeren in lineaire tijd en het kleinste element verwijderen
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// IndexedHeap gebruiken om taakhandles te beheren waarvan de prioriteit op elk moment kan worden geannuleerd of aangepast
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Ontwerp en kenmerken

- Het naar beneden en naar boven filteren gebruikt gatverplaatsing, waardoor het aantal array-schrijfoperaties per uitwisseling wordt verminderd
- `IndexedHeap` hergebruikt interne opslag via een stack van vrije slots en wist referenties onmiddellijk bij het verwijderen van elementen, zodat de GC ze kan opruimen
- `Handle`-objecten bevatten de slotgeneratie en de epoch van nulstellen, waardoor wordt voorkomen dat reeds verwijderde of gewiste handles per ongeluk nieuwe items manipuleren

## Interfacebeschrijving

### Universele minimumheap

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: creëert een lege heap op basis van `Compare` of een aangepaste comparator
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: heap construeren in lineaire tijd
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: elementen toevoegen aan de heap, elementen uit de heap halen en de top in één downward-sift vervangen

### Indexeerbare minimumheap

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: indexeerbare minimumheap creëren
- `push(val)`: voegt een element in en retourneert een ondoorzichtige `Handle` die kan worden gebruikt om het te lokaliseren
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: het kleinste item opvragen of verwijderen
- `remove(handle)` / `update(handle, val)`: een node verwijderen of bijwerken op basis van de handle in logaritmische tijd en de heap-volgorde herstellen; als de handle ongeldig is, wordt `None` geretourneerd
- `length()` / `is_empty()` / `clear()`: het aantal elementen opvragen en de heap wissen en resetten (waardoor oude handles ongeldig worden)

Zie de broncode en tests in [heap](https://github.com/anydb-run/api/tree/main/heap).
