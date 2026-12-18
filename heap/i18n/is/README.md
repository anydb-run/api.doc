# heap

Almennur tvíundarminni-hópur og vísanlegur minni-hópur í hreinu MoonBit, án ytri háðra, sem styður jafnframt Native, Wasm-GC, Wasm og JS sem markum.

`MinHeap` býður upp á léttan forgangsbíla og Floyd-byggingu í línulegum tíma. `IndexedHeap` styður með `Handle` sem inniheldur kynslóðar- og tímabilavottanir að fjarlægja og uppfæra forgang hvaða atriðis sem er í logaritmískum tíma, sem hentar vel fyrir ósamhliða tímasetningu og fjarlægingu óvirkra tenginga.

## Notkunardæmi

Innleiðið í `moon.pkg`:

```moonbit
import {
  "anydb/api/heap",
}
```

Notið venjulegan minni-hóp og vísanlegan minni-hóp sem hægt er að fjarlægja og breyta:

```moonbit
// Byggja hópinn á staðnum í línulegum tíma og fjarlægja minnsta atriðið
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Nota IndexedHeap til að stjórna verkefnahandföngum sem hægt er að afnema eða stilla forgang á hvenær sem er
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Hönnun og eiginleikar

- Niðurfletting og uppflötun nota flutning tóms staðar til að draga úr fjölda skrif í fylkið við hverja skiptingu
- `IndexedHeap` endurnýtir innra minni með stakastak tóms staða og hreinsar tilvísanir samstundis þegar atriði er fjarlægt svo veltanir geti endurheimt minnið
- `Handle` ber með sér staðakynslóð og hreinsunartímabil til að koma í veg fyrir að fjarlægt eða hreinsað handfang óvart virki á nýskrifuð atriði

## Skýring á viðmótum

### Almennur minni-hópur

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: býr til tóma hóp út frá `Compare` eða sérsniðinni samanburðarreglu
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: byggja hóp í línulegum tíma
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: bæta við í hópnum, fjarlægja úr hópnum og skipta út efsta atriðinu með einni niðurflettingu

### Vísanlegur minni-hópur

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: byggja vísanlegan minni-hóp
- `push(val)`: setur inn atriði og skilar óskýrilegu `Handle` sem hægt er að nota til að finna það
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: leita að eða fjarlægja minnsta atriðið
- `remove(handle)` / `update(handle, val)`: fjarlægja eða uppfæra hnút út frá handfangi í logaritmískum tíma og endurröðum hópnum; skilar `None` ef handfangið er ógilt
- `length()` / `is_empty()` / `clear()`: athuga fjölda atriða, hreinsa og endurstilla (gerir gömul handföng ógild)

Heimildarkóði og prófanir sjást í [heap](https://github.com/anydb-run/api/tree/main/heap).
