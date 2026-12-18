# heap

Bibliotecă generală de heap minim binar și heap minim indexat, implementată integral în MoonBit, fără dependențe externe, care suportă simultan țintele Native, Wasm-GC, Wasm și JS.

`MinHeap` oferă o coadă de prioritate ușoară și construcția heap-ului în timp liniar prin algoritmul Floyd, iar `IndexedHeap`, prin intermediul unor `Handle` dotate cu verificări de generație și epocă, permite ștergerea și actualizarea priorității oricărui element în timp logaritmic, fiind potrivit pentru programarea temporizatoarelor asincrone și eliminarea conexiunilor inactive.

## Exemple de utilizare

Se importă în `moon.pkg`:

```moonbit
import {
  "anydb/api/heap",
}
```

Utilizare a unui heap minim obișnuit și a unui heap minim indexat care permite ștergeri și modificări dinamice:

```moonbit
// Construiește heap-ul pe loc în timp liniar și extrage elementul minim
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Folosește IndexedHeap pentru a gestiona handle-uri de sarcini care pot fi anulate ori când sau ale căror priorități pot fi ajustate
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Design și caracteristici

- Filtrarea descendentă și cea ascendentă folosesc mutarea unei găuri, reducând numărul de scrieri în tablou la fiecare schimb.
- `IndexedHeap` reutilizează stocarea internă printr-o stivă de sloturi libere și golește imediat referințele la eliminarea elementelor, pentru a permite colectorului de gunoi să le recupereze.
- `Handle` conține generația slotului și epoca de golire, prevenind ca handle-urile deja șterse sau goale să acționeze din greșeală asupra intrărilor nou scrise.

## Descrierea interfețelor

### Heap minim general

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: creează un heap gol pe baza unui `Compare` sau a unui comparator personalizat.
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: construiește heap-ul în timp liniar.
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: operații de inserare, extragere și înlocuire a elementului de vârf printr-o singură filtrare descendentă.

### Heap minim indexat

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: creează un heap minim indexat.
- `push(val)`: inserează un element și returnează un `Handle` opac ce permite localizarea sa.
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: interoghează sau extrage intrarea minimă.
- `remove(handle)` / `update(handle, val)`: șterge sau actualizează nodul corespunzător handle-ului în timp logaritmic și rearanjează ordinea heap-ului; returnează `None` dacă handle-ul a devenit invalid.
- `length()` / `is_empty()` / `clear()`: interoghează numărul de elemente și golește sau resetează heap-ul (făcând handle-urile vechi invalide).

Codul sursă și testele se găsesc în [heap](https://github.com/anydb-run/api/tree/main/heap).
