# lru

Visą MoonBit kalba įgyvendinta didelio našumo apibendrinta LRU podėlio biblioteka, palaikanti tiek Native, tiek Wasm-GC tikslus.

Naudojama statinio indeksų masyvo, dvikryptės grandinės indeksų ir laisvųjų vietų panaudojimo grandinės konstrukcija; po sušilimo skaitymas, rašymas ir pašalinimas atliekami vidutiniškai pastoviu laiku, be dažno mazgų objektų paskirstymo; pašalinant, ištrinant ar mažinant elementus, automatiškai išvalomos raktų ir reikšmių nuorodos, kad GC laiku juos atlaisvintų.

## Naudojimo pavyzdys

Įtraukite į `moon.pkg`:

```moonbit
import {
  "anydb/api/lru",
}
```

Sukurkite fiksuotos talpos podėlį, užklausos pataikymo iškėlimą ir aiškų išankstinį pašalinamų vietų rezervavimą:

```moonbit
// Sukurti podėlį su didžiausia talpa ir įrašyti raktų-reikšmių poras
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Skaitymo pataikymas perkels elementą į neseniausiai naudotų galą, o peek išlaikys pradinę tvarką
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Prieš įrašant naują elementą galima iš anksto pašalinti seniausiai nenaudotą elementą, kad būtų sujungtos išorinio valymo sąnaudos
let pre_evict = cache.evict_if_full()
```

## Konstrukcija ir našumas

- Pagrindiniame lygmenyje dvikryptei grandinei prižiūrėti vietoj krūvos rodyklių naudojami sveikųjų skaičių indeksai, tai mažina GC skenavimo apkrovą ir gerina podėlio lokalumą
- Laisvųjų vietų grandinė kartu su `Map[K, Int]` indeksu užtikrina, kad `get`, `put` ir `remove` visi turi pastovų laiko sudėtingumą
- Pateikiami `evict_if_full()` ir `pop_lru()`, leidžiantys viršutiniam sluoksniui (pvz., PostgreSQL iš anksto paruoštų sakinių podėliui) pašalinimo metu sinchroniškai sujungti sakinių uždarymo pranešimus į tą patį tinklo raundą
- Palaikomas dinaminis talpos keitimas veikimo metu (`resize`) ir nulinės talpos išjungimo režimas

## Sąsajos aprašymas

### Konstravimas ir talpos užklausa

- `Lru(capacity)`: sukuria podėlį pagal didžiausią elementų skaičių; neteigiama talpa automatiškai išjungia podėlio veikimą
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: užklausia arba dinamiškai mažina talpą; viršijus ribą, LRU tvarka grąžinamas pašalintų elementų sąrašas

### Skaitymo, rašymo ir pašalinimo operacijos

- `get(key)` / `peek(key)` / `contains(key)`: ieško elemento; tik `get` atnaujina neseniausiai naudotų tvarką
- `peek_mru()` / `peek_lru()`: peržiūri pirmąjį ir paskutinį elementus nekeisdami tvarkos
- `iter()`: iteruoja raktų-reikšmių poras nuo neseniausiai naudotų iki seniausiai nenaudotų
- `put(key, val)` / `get_or_insert(key, init)`: įrašo arba atidėtai inicializuoja; kai talpa pilna, grąžina pašalintą seną raktų-reikšmių porą
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: tikslus pašalinimas, vieno elemento ištrynimas arba vidinės saugyklos atkūrimas

Šaltinio kodas ir testai rasite [lru](https://atomgit.com/anydb/api/tree/main/lru).
