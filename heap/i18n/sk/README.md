# heap

Univerzálna knižnica binárnej minimálnej haldy a indexovanej minimálnej haldy implementovaná výlučne v MoonBite, bez externých závislostí, s podporou cieľov Native, Wasm-GC, Wasm aj JS.

`MinHeap` poskytuje ľahkú prioritnú frontu a konštrukciu haldy algoritmom Floyda v lineárnom čase. `IndexedHeap` prostredníctvom `Handle` s generáciou a kontrolou epochy umožňuje odstránenie a aktualizáciu priority ľubovoľného prvku v logaritmickom čase, čo je vhodné pre plánovanie asynchrónnych časovačov a odstraňovanie nečinných pripojení.

## Príklad použitia

Importujte do `moon.pkg`:

```moonbit
import {
  "anydb/api/heap",
}
```

Použitie bežnej minimálnej haldy a indexovanej minimálnej haldy s možnosťou dynamického odstraňovania a úprav:

```moonbit
// Konštrukcia haldy na mieste v lineárnom čase a vybratie najmenšieho prvku
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Správa handleov úloh pomocou IndexedHeap, ktoré možno kedykoľvek zrušiť alebo upraviť ich prioritu
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Návrh a vlastnosti

- Preklopovanie nadol a nahor využíva presúvanie prázdnej pozície, čím sa znižuje počet zápisov do poľa pri každej výmene.
- `IndexedHeap` opätovne využíva interné úložisko prostredníctvom zásobníka voľných slotov a po odstránení prvku okamžite vymaže odkazy, aby ich mohol GC uvoľniť.
- `Handle` obsahuje generáciu slotu a epochu vynulovania, čím sa zabráni nesprávnym operáciám na novovložených položkách pomocou už odstránených alebo vymazaných handleov.

## Popis rozhrania

### Univerzálna minimálna haldy

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: vytvorí prázdnu haldu podľa `Compare` alebo vlastného komparátora.
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: konštrukcia haldy v lineárnom čase.
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: vloženie do haldy, vybratie prvku a operácia nahradenia vrcholového prvku jednou preklopovacou fázou.

### Indexovaná minimálna haldy

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: vytvorí indexovanú minimálnu haldu.
- `push(val)`: vloží prvok a vráti neprehľadný `Handle`, ktorý možno použiť na jeho lokalizáciu.
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: vyhľadá alebo vyberie najmenšiu položku.
- `remove(handle)` / `update(handle, val)`: podľa handleu odstráni alebo aktualizuje uzol v logaritmickom čase a preusporiada haldu; ak je handle neplatný, vráti `None`.
- `length()` / `is_empty()` / `clear()`: získa počet prvkov, overí prázdnotu alebo vymaže a vynuluje haldu (čím sa staré handley stanú neplatnými).

Zdrojový kód a testy nájdete v [heap](https://github.com/anydb-run/api/tree/main/heap).
