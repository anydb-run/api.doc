# lb

Slodzes līdzsvarošanas un eksponenciālās atkāpes algoritmu bibliotēka, kas pilnībā implementēta MoonBit, bez ārējām atkarībām un vienlaikus atbalsta Native, Wasm-GC, Wasm un JS mērķus.

Atsevišķi izdalīti vienmērīgās svērtās cikliskās apstrādes, vienādas varbūtības un svērtās nejaušās sajaukšanas, kā arī nogrieztās eksponenciālās atkāpes ar džiteru algoritmi; tie nav saistīti ar sistēmas pulksteni vai nejaušības avotu, tādējādi atvieglojot deterministisku vienībtestēšanu un atkārtotu izmantošanu dažādās platformās.

## Lietošanas piemērs

Iekļaujiet to `moon.pkg`:

```moonbit
import {
  "anydb/api/lb",
}
```

Konfigurējiet eksponenciālo atkāpi un vienmērīgas svērtas cikliskas apstrādes plānotāju:

```moonbit
// Aprēķina attempt. atkārtotā savienojuma izveides mēģinājuma aizkavi, ierobežo to ar maksimālo vērtību un piemēro džitera stratēģiju
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Izveido vienmērīgas svērtas cikliskas apstrādes plānotāju atbilstoši svariem
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Aprēķina kandidātmezglu sektora pārejas secību kļūmes gadījumā uz vietas
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algoritmi un iespējas

- `Swrr`, ja visu mezglu svari ir vienādi, izmanto konstanta laika kursora cikliskās apstrādes ātro izpildes ceļu; ja svari nav vienādi, tiek saglabāts vienmērīgs sadalījums, novēršot augsta svara mezglu nepārtrauktu izvēli pēc kārtas
- `Swrr::order_subset`, `uniform_shuffle` un `weighted_shuffle` atbalsta pārkārtošanu uz vietas norādītajā indeksu intervālā bez papildu sektoru atmiņas piešķiršanas
- `Backoff::delay_ms` izmanto bitu operācijas augšējās robežas nogriešanai un `Int64` aritmētiku, lai novērstu bitu nobīdes pārpildīšanos, un atbalsta `None`, `Full` un `Equal` džitera režīmus

## Interfeisa apraksts

### Eksponenciālā aizture ar nogriešanu

- `Jitter`: džitera režīmu uzskaitījums (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: izveido konfigurāciju un aprēķina aiztures ilgumu milisekundēs

### Vienmērīgi svērta cikliskā apkalpošana un sajaukšana

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: izveido un atiestata plānošanas stāvokli
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: atlasa nākamo mezglu vai nosaka kandidātu sektora prioritāšu secību
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: vienāda svara un svērta sajaukšana bez atkārtojumiem

### Kļūdu tipi

- `LbError`: ietver `InvalidBackoff` un `InvalidWeights`, nodrošina `message()` metodi

Pirmkodu un testus skatiet [lb](https://github.com/anydb-run/api/tree/main/lb).
