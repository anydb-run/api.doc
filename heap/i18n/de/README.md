# heap

Eine rein in MoonBit implementierte, universelle Binär-Min-Heap- und indexierbare Min-Heap-Bibliothek ohne externe Abhängigkeiten, die gleichzeitig die Ziele Native, Wasm-GC, Wasm und JS unterstützt.

`MinHeap` bietet eine leichtgewichtige Prioritätswarteschlange sowie den linearen Floyd-Heap-Aufbau; `IndexedHeap` unterstützt über generationen- und epochenbasierte `Handle` das Löschen und die Prioritätsaktualisierung beliebiger Elemente in logarithmischer Zeit – ideal für asynchrone Timer-Scheduling und Idle-Verbindungsbereinigung.

## Anwendungsbeispiele

In `moon.pkg` einbinden:

```moonbit
import {
  "anydb/api/heap",
}
```

Gewöhnlicher Min-Heap und dynamisch lösch- bzw. änderbarer indexierbarer Min-Heap:

```moonbit
// Heap in linearer Zeit an Ort und Stelle aufbauen und das kleinste Element entfernen
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// IndexedHeap verwenden, um Task-Handles zu verwalten, die jederzeit storniert oder priorisiert werden können
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Design und Merkmale

- Absenken und Anheben nutzen Lückenverschiebung, um die Anzahl der Array-Schreibzugriffe pro Tausch zu reduzieren.
- `IndexedHeap` wiederverwendet den internen Speicher über einen Stapel freier Slots und setzt Referenzen beim Entfernen von Elementen sofort zurück, damit der GC sie freigeben kann.
- `Handle` enthält die Slot-Generation und eine Null-Epoche, um Fehloperationen durch bereits gelöschte oder geleerte Handles auf neu geschriebene Einträge zu vermeiden.

## Schnittstellenbeschreibung

### Universeller Min-Heap

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: Erzeugt einen leeren Heap anhand eines `Compare`-Objekts oder eines benutzerdefinierten Vergleichers.
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: Heap-Aufbau in linearer Zeit.
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: Ein- und Ausstoßen sowie einmaliges Absenken zum Ersetzen des Heap-Kopfs.

### Indexierbarer Min-Heap

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: Erzeugt einen indexierbaren Min-Heap.
- `push(val)`: Fügt ein Element ein und gibt einen undurchsichtigen `Handle` zur Lokalisierung zurück.
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: Ruft das kleinste Element ab oder entfernt es.
- `remove(handle)` / `update(handle, val)`: Löscht oder aktualisiert den Knoten anhand des Handles in logarithmischer Zeit und ordnet den Heap neu; bei ungültigem Handle wird `None` zurückgegeben.
- `length()` / `is_empty()` / `clear()`: Ermittelt die Elementanzahl, leert den Heap und setzt ihn zurück (ungültig macht alte Handles).

Quellcode und Tests unter [heap](https://github.com/anydb-run/api/tree/main/heap).
