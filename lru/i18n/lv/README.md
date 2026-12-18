# lru

Tīri MoonBit valodā rakstīta augstas veiktspējas ģenerisko datu tipu LRU kešatmiņas bibliotēka, kas atbalsta gan Native, gan Wasm-GC mērķplatformas.

Izmanto statisku indeksu masīvu, divvirzienu saraksta indeksus un brīvo vietu atgūšanas sarakstu; pēc iesildīšanās lasīšana, rakstīšana un izmešana tiek pabeigta ar vidēji konstantu laiku bez biežas mezglu objektu piešķiršanas; elementu izmešanas, dzēšanas vai tilpuma samazināšanas gadījumā atslēgu un vērtību atsauces tiek automātiski iztīrītas, lai GC varētu tās savlaicīgi atgūt.

## Lietošanas piemērs

Importēt no `moon.pkg`:

```moonbit
import {
  "anydb/api/lru",
}
```

Izveidot fiksēta tilpuma kešatmiņu, trāpījuma meklēšanas uzlabošana un skaidri rezervētas izmešanas vietas:

```moonbit
// Izveidot kešatmiņu ar tilpuma ierobežojumu un ierakstīt atslēgas-vērtības pārus
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Trāpījuma gadījumā lasīšana pārvieto elementu uz nesen izmantoto galu, savukārt peek saglabā sākotnējo secību
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Pirms jauna elementa ierakstīšana var iepriekš izmest senāk neizmantoto elementu, lai apvienotu ārējās tīrīšanas izmaksas
let pre_evict = cache.evict_if_full()
```

## Arhitektūra un veiktspēja

- Zemākajā līmenī divvirzienu sarakstu uztur ar veselu skaitļu indeksiem, nevis kaudzes rādītājiem, samazinot GC skenēšanas slodzi un uzlabojot kešatmiņas lokālumu
- Brīvo vietu saraksts kopā ar `Map[K, Int]` indeksu nodrošina, ka `get`, `put` un `remove` ir konstanta laika sarežģītības
- Pieejami `evict_if_full()` un `pop_lru()`, kas ļauj augstākajam līmenim (piemēram, PostgreSQL iepriekš kompilētu apstrādājumu kešatmiņai) izmešanas brīdī sinhroni apvienot slēgtu apstrādājumu ziņojumus vienā tīkla apgaitā
- Atbalsta dinamisku tilpuma pielāgošanu darbošanās laikā (`resize`) un nulles tilpuma atspējošanas režīmu

## Saskarnes apraksts

### Konstruēšana un tilpuma pārbaude

- `Lru(capacity)`: izveido kešatmiņu atbilstoši maksimālajam elementu skaitam; ja tilpums nav pozitīvs, kešatmiņas darbība tiek automātiski atspējota
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: pārbauda vai dinamiski samazina tilpumu; ja tiek pārsniegts maksimālais tilpums, atgriež izmesto elementu sarakstu LRU secībā

### Lasīšanas, rakstīšanas un izmešanas darbības

- `get(key)` / `peek(key)` / `contains(key)`: meklē elementu; tikai `get` atjaunina nesen izmantoto secību
- `peek_mru()` / `peek_lru()`: apskata galvas un astes elementus, nemainot secību
- `iter()`: iterē pa atslēgu-vērtību pāriem secībā no nesen izmantotajiem līdz senāk neizmantotajiem
- `put(key, val)` / `get_or_insert(key, init)`: ieraksta vai aizkavēti inicializē; ja tilpums ir pilns, atgriež izmesto veco atslēgas-vērtības pāri
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`：precīza izmešana, viena ieraksta dzēšana vai iekšējās krātuves atiestatīšana

Pirmkods un testi skatāmi [lru](https://atomgit.com/anydb/api/tree/main/lru)。
