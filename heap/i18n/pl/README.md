# heap

Uniwersalna biblioteka binarnego min-heapa oraz min-heapa z indeksowaniem, zaimplementowana w czystym MoonBicie, bez zewnętrznych zależności, obsługująca cele Native, Wasm-GC, Wasm i JS.

`MinHeap` zapewnia lekką kolejkę priorytetową oraz budowę heapa metodą Floyda w czasie liniowym, a `IndexedHeap` za pomocą `Handle` z weryfikacją generacji i epoki umożliwia usuwanie dowolnego elementu oraz aktualizację jego priorytetu w czasie logarytmicznym — idealne do harmonogramowania asynchronicznych timerów i usuwania nieaktywnych połączeń.

## Przykłady użycia

Import w `moon.pkg`:

```moonbit
import {
  "anydb/api/heap",
}
```

Użycie zwykłego min-heapa oraz min-heapa z indeksowaniem, umożliwiającego dynamiczne usuwanie i modyfikację:

```moonbit
// Budowa heapa in-place w czasie liniowym i usunięcie najmniejszego elementu
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Użycie IndexedHeap do zarządzania uchwytami zadań, które można w dowolnym momencie anulować lub zmienić ich priorytet
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Projekt i cechy

- Operacje zaciekania w dół i w górę wykorzystują przesuwanie pustych miejsc, co zmniejsza liczbę zapisów do tablicy przy każdej zamianie
- `IndexedHeap` ponownie wykorzystuje wewnętrzne miejsce przechowywania za pomocą stosu wolnych slotów, a po usunięciu elementu natychmiast czyści referencje, aby umożliwić odzyskanie pamięci przez GC
- `Handle` zawiera informację o generacji slotu oraz epoce zerowania, co zapobiega przypadkowym operacjom na nowo wprowadzonych wpisach za pomocą uchwytów, które zostały już usunięte lub wyczyszczone

## Opis interfejsu

### Uniwersalny min-heap

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: tworzy pusty heap na podstawie `Compare` lub niestandardowego komparatora
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: budowa heapa w czasie liniowym
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: operacje dodawania i usuwania elementów oraz pojedynczej operacji zaciekania w dół w celu zastąpienia elementu na szczycie

### Min-heap z indeksowaniem

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: tworzy min-heap z indeksowaniem
- `push(val)`: wstawia element i zwraca nieprzejrzysty `Handle` służący do jego lokalizacji
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: odczyt lub usunięcie najmniejszego elementu
- `remove(handle)` / `update(handle, val)`: usuwa lub aktualizuje węzeł na podstawie uchwytu w czasie logarytmicznym i reorganizuje kolejność w heapie; jeśli uchwyt jest nieprawidłowy, zwraca `None`
- `length()` / `is_empty()` / `clear()`: zwraca liczbę elementów, sprawdza, czy heap jest pusty, oraz czyści i resetuje heap (co unieważnia stare uchwyty)

Kod źródłowy i testy znajdują się w [heap](https://github.com/anydb-run/api/tree/main/heap).
