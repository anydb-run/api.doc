# lru

Bibliotekë LRU e përgjithshme me performancë të lartë, e implementuar plotësisht me MoonBit, që mbështet njëkohësisht objektivat Native dhe Wasm-GC.

Përdor një varg indeksimi statik, të kombinuar me indekse vargu të lidhur dyanshëm dhe një varg të lidhur për rikthimin e vendeve të lira. Pas fazës së ngrohjes, leximi, shkrimi dhe eliminimi kryhen brenda kohës konstante të amortizuar, pa alokim të shpeshtë objektesh nyjesh; gjatë eliminimit, fshirjes ose zvoglimit të numrit të elementeve, referencat e çelësve dhe vlerave çlirohen automatikisht, në mënyrë që GC-ja t'i rikuperojë në kohë.

## Shembull përdorimi

Importohet në `moon.pkg`:

```moonbit
import {
  "anydb/api/lru",
}
```

Krijimi i një keshë me kapacitet të fiksuar, ngritja e rendit te gjetjet e suksesshme dhe rezerva e eksplicitë e vendeve për eliminim:

```moonbit
// Krijohet një keshë me kufi kapaciteti dhe shkruhen çiftet çelës-vlerë
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Një gjetje e suksesshme e zhvendos atë në skajin e përdorimit më të fundit, ndërsa peek e mbajnë rendin fillestar
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Para se të shkruhet një element i ri, mund të eliminohet paraprakisht elementi i përdorur më herët, për ta bashkuar barrën e pastrimit të jashtëm
let pre_evict = cache.evict_if_full()
```

## Projektimi dhe performanca

- Shtresa bazë përdor indekse të numrave të plotë në vend të treguesve të heap-it për të mbajtur vargun e lidhur dyanshëm, duke zvogëluar barrën e skanimit të GC-së dhe duke përmirësuar lokalitetin e keshës
- Vargu i lidhur i vendeve të lira, së bashku me indeksin `Map[K, Int]`, siguron që `get`, `put` dhe `remove` të kenë të gjitha kompleksitet kohor konstant
- Ofron `evict_if_full()` dhe `pop_lru()`, duke mundësuar që shtresat e sipërme (si keshja e deklaratave të parapërgatitura e PostgreSQL-it) t'i bashkëngjisin mesazhet e mbylljes së deklaratave në të njëjtën udhëtim rrjeti kur ndodh eliminimi
- Mbështet rregullimin dinamik të kapacitetit gjatë ekzekutimit (`resize`) dhe modalitetin e çaktivizimit me kapacitet zero

## Dokumentimi i ndërfaqes

### Krijimi dhe kontrolli i kapacitetit

- `Lru(capacity)`: Krijon një keshë sipas numrit maksimal të elementeve; një kapacitet jo pozitiv e çaktivizon automatikisht funksionalitetin e keshës
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: Kontrollon ose zvogëlon dinamikisht kapacitetin; kur tejkalohet kufiri, kthen një listë të elementeve të eliminuara sipas rendit LRU

### Veprimet e leximit, shkrimit dhe eliminimit

- `get(key)` / `peek(key)` / `contains(key)`: Kërkon elemente; vetëm `get` e përditëson rendin e përdorimit më të fundit
- `peek_mru()` / `peek_lru()`: Shikon elementet e kryes dhe të fundit pa ndryshuar rendin
- `iter()`: Përsërit çiftet çelës-vlerë sipas rendit nga ai i përdorurit më së fundit deri te ai i përdorurit më herët
- `put(key, val)` / `get_or_insert(key, init)`: Shkruan ose inicion me vonesë; kur keshja është e mbushur, kthen çiftin e vjetër çelës-vlerë të eliminuar
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: Eliminim me saktësi, fshirje e një elementi të vetëm ose rrisje e ruajtjes së brendshme

Kodi burimor dhe testet gjenden në [lru](https://atomgit.com/anydb/api/tree/main/lru).
