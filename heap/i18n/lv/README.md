# heap

Universāla binārā minimālā kaudzes un indeksējamās minimālās kaudzes bibliotēka, kas pilnībā īstenota MoonBit, bez ārējām atkarībām, ar atbalstu Native, Wasm-GC, Wasm un JS mērķiem.

`MinHeap` nodrošina vieglu prioritāto rindu un lineāra laika Floyda kaudzes izveidi, savukārt `IndexedHeap` ar paaudžu un laikmetu validācijas mehānismu aprīkotiem `Handle` atbalsta jebkura elementa dzēšanu un prioritātes atjaunināšanu logaritmiskā laikā — piemērots asinhronu taimeru plānošanai un nedarbojošos savienojumu izmešanai.

## Lietošanas piemērs

Importējiet no `moon.pkg`:

```moonbit
import {
  "anydb/api/heap",
}
```

Izmantojot parasto minimālo kaudzi un indeksēto minimālo kaudzi, kurā elementus var dinamiski dzēst un mainīt:

```moonbit
// Lineāra laika kaudzes izveide uz vietas un minimālā elementa izņemšana
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Izmantojot IndexedHeap, pārvaldiet uzdevumu rokturus, kurus jebkurā laikā var atcelt vai kuru prioritāti var pielāgot
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Arhitektūra un īpašības

- Lejup- un augšupfiltrēšanā tiek izmantota tukšuma pārvietošana, samazinot katras apmaiņas laikā veicamo ierakstu atjauninājumu skaitu masīvā
- `IndexedHeap` atkārtoti izmanto iekšējo atmiņu, izmantojot brīvo šūnu kaudzi, un, elementu noņemot, nekavējoties iztukšo tā norādi, lai GC to varētu atgūt
- `Handle` satur šūnas paaudzi un nulles laikmeta atzīmi, novēršot situācijas, kad jau dzēsts vai iztukšots rokturis netīšām tiek izmantots pret jaunu ierakstu

## Saskarnes apraksts

### Universālā minimālā kaudze

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: izveido tukšu kaudzi, izmantojot `Compare` vai pielāgotu salīdzinātāju
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: izveido kaudzi lineārā laikā
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: elementu pievienošana kaudzei, izņemšana, augšējā elementa apskate, augšējā elementa aizstāšana ar vienu lejupfiltrēšanas darbību, elementu skaita pārbaude, tukšuma pārbaude un kaudzes iztīrīšana

### Indeksējamā minimālā kaudze

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: izveido indeksējamu minimālo kaudzi
- `push(val)`: ievieto elementu un atgriež netošu `Handle`, ar kura palīdzību to var atrast
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: pārbauda vai izņem mazāko elementu
- `remove(handle)` / `update(handle, val)`: pēc roktura logaritmiskā laikā dzēš vai atjaunina mezglu un pārkārto kaudzi; ja rokturis vairs nav derīgs, tiek atgriezts `None`
- `length()` / `is_empty()` / `clear()`: pārbauda elementu skaitu, iztukšo un atiestata kaudzi, padarot vecos rokturus nederīgus

Pilns kods un testi pieejami [heap](https://github.com/anydb-run/api/tree/main/heap).
