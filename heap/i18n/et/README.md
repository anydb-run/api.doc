# heap

Puhtalt MoonBitis realiseeritud universaalne binaarne minimaalheap ja indekseeritav minimaalheap raamatukogu, misel pole ühtegi väliseid sõltuvusi ning mis toetab sihtmärke Native, Wasm-GC, Wasm ja JS.

`MinHeap` pakub kergelist eelisjärjekorda ja lineaarse ajaga Floydi heap'i ehitamist; `IndexedHeap` toetab mis tahes elemendi logaritmilise ajaga eemaldamist ja prioriteedi uuendamist läbi põlvkonna- ja ajastukontrolliga `Handle`'i, mistõttu sobib see asünkroonsete taimerite ajastamiseks ja ühenduste tühikäigul eemaldamiseks.

## Kasutusnäide

Lisa `moon.pkg`-i:

```moonbit
import {
  "anydb/api/heap",
}
```

Tavalise minimaalheap'i ja dünaamiliselt eemaldatava ning muudetava indekseeritava minimaalheap'i kasutamine:

```moonbit
// Lineaarse ajaga kohapealne heap'i ehitamine ja minimaalse elemendi eemaldamine
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// IndexedHeap'i kasutamine ülesannete käepidemete haldamiseks, mille tühistamist või prioriteedi muutmist saab teha igal ajal
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Disain ja omadused

- Allapoole ja ülespoole liikumisel kasutatakse õõnsuse nihutamist, et vähendada iga vahetuse korral massiivi tagasikirjutamiste arvu
- `IndexedHeap` taaskasutab sisemist salvestusruumi tühjade pesade virna abil ning tühjendab eemaldatud elementide viited kohe, et GC saaks need taaskasutusele võtta
- `Handle` kannab kaasas pessa põlvkonna- ja nullimisaegast, et vältida juba eemaldatud või tühjendatud käepidemete juhuslikke toiminguid uutele sisestatud üksustele

## Liidesed

### Universaalne minimaalheap

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: loob tühja heap'i `Compare`'i või kohandatud võrdleja põhjal
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: ehitab heap'i lineaarse ajaga
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: heap'i sisestamine, eemaldamine ja ühe allapoole liikumisega tipu asendamine

### Indekseeritav minimaalheap

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: loob indekseeritava minimaalheap'i
- `push(val)`: sisestab elemendi ja tagastab läbipaistmatu `Handle`'i, mis määrab elemendi asukoha
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: päring minimaalsele elemendile või selle eemaldamine
- `remove(handle)` / `update(handle, val)`: eemaldab või uuendab käepideme põhjal sõlme logaritmilise ajaga ja korrastab heap'i järjekorra; kui käepide on kehtetu, tagastab `None`
- `length()` / `is_empty()` / `clear()`: päring elementide arvu kohta ning tühjendamine ja lähtestamine (muudab vanad käepidemed kehtetuks)

Lähtekood ja testid asuvad aadressil [heap](https://github.com/anydb-run/api/tree/main/heap).
