# heap

Univerzalna biblioteka binarnog minimalnog heapa i minimalnog heapa s indeksiranjem, implementirana isključivo u MoonBitu, bez vanjskih ovisnosti, koja podržava ciljeve Native, Wasm-GC, Wasm i JS.

`MinHeap` pruža laganu prioritetsku čekalicu i Floydovu izgradnju heapa u linearnom vremenu, dok `IndexedHeap` putem `Handle`-ova s generacijskom i epoch provjerom omogućuje brisanje i ažuriranje prioriteta proizvoljnih elemenata u logaritamskom vremenu, što ga čini prikladnim za asinkrono raspoređivanje tajmera i uklanjanje neaktivnih veza.

## Primjeri uporabe

Uvesti u `moon.pkg`:

```moonbit
import {
  "anydb/api/heap",
}
```

Uporaba običnog minimalnog heapa i indeksiranog minimalnog heapa koji dopušta dinamičko brisanje i izmjene:

```moonbit
// Izgradnja heapa na mjestu u linearnom vremenu i uklanjanje najmanjeg elementa
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Uporaba IndexedHeap-a za upravljanje ručkama zadataka čiji se prioritet može u bilo kojem trenutku otkazati ili prilagoditi
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Dizajn i značajke

- Spuštanje i podizanje koriste premještanje praznog mjesta kako bi se smanjio broj zapisivanja u niz pri svakoj zamjeni
- `IndexedHeap` ponovno koristi unutarnju pohranu putem steka praznih utora te odmah briše reference pri uklanjanju elemenata kako bi ih GC mogao preuzeti
- `Handle` nosi generaciju utora i epoch brisanja, čime se sprječava da već obrisane ili ispražnjene ručke slučajno djeluju na novouređene stavke

## Opis sučelja

### Univerzalni minimalni heap

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: stvara prazan heap prema `Compare` ili prilagođenom komparatoru
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: izgradnja heapa u linearnom vremenu
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: operacije dodavanja u heap, uklanjanja s vrha i zamjene vrha pojedinačnim spuštanjem

### Minimalni heap s indeksiranjem

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: stvara minimalni heap s indeksiranjem
- `push(val)`: umeće element i vraća netransparentni `Handle` koji se može upotrijebiti za njegovo lociranje
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: upit ili uklanjanje najmanje stavke
- `remove(handle)` / `update(handle, val)`: briše ili ažurira čvor prema ručki u logaritamskom vremenu te ponovno uređuje heap; ako je ručka nevažeća, vraća `None`
- `length()` / `is_empty()` / `clear()`: upit broja elemenata te pražnjenje i ponovno postavljanje (čime stare ručke postaju nevažeće)

Izvorni kod i testovi dostupni su u [heap](https://github.com/anydb-run/api/tree/main/heap).
