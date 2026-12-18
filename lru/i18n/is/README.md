# lru

Hágæði alger LRU-geymslusbókari smíðaður í hreinum MoonBit, sem styður bæði Native- og Wasm-GC-markmið.

Hönnunin notar stöðuga vísitöflu í samspili við tvíhliða tengd lista yfir vísa og lista yfir lausas staðir til endurheimta. Eftir upphitun taka lesingar, skriftir og útskiptingar fram á fastan meðaltalstíma án tíðra hlutaúthlutana. Þegar atriði er útskipt, eytt eða rúmdin minnkuð eru lykil- og gildivísunir sjálfkrafa hreinsuð svo GC geti endurheimtað minnið án tafar.

## Dæmi um notkun

Innleiðið í `moon.pkg`:

```moonbit
import {
  "anydb/api/lru",
}
```

Búa til geymslu með föstu rúmd, sýna hvernig högg við leit hækka röð atriða og fyrirframkjarfa útskiptingarstaði:

```moonbit
// Búa til geymslu með hámarksrúmd og skrifa lykil-gildi-par
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Lesing sem hittir færir atriðið að nýlegasta endanum, en peek heldur upprunalegri röð
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Áður en nýjum stöðlum er skráð má fyrirfram útskipta lengst ónotaða atriði til að sameina ytri hreinsunarútgjöld
let pre_evict = cache.evict_if_full()
```

## Hönnun og afkastagetu

- Grundvallagerið notar heiltalsvísa í stað stakapunkta til að viðhalda tvíhliða tengdri listu, sem dregur úr álagi á GC-skönnun og eykur staðbundna aðgang að geymslunni.
- Listi yfir lausas staðir og vísitalan `Map[K, Int]` tryggja að `get`, `put` og `remove` hafi allir fastan tímakostnað.
- Býður upp á `evict_if_full()` og `pop_lru()`, sem gera yfirbyggingum (eins og geymslu fyrir forskeyttar setningar í PostgreSQL) kleift að sameina lokaðar setningaskilaboð við sömu netferð þegar útskipting á sér stað.
- Styður stöðbreytanlega rúmdarstillingu á keyrslutíma (`resize`) og rúmdarleysi sem slökkvar á geymslunni.

## Skýring á viðmóti

### Smíði og rúmdarkönnun

- `Lru(capacity)`: Smíðir geymslu út frá hámarksfjölda atriða; rúmd sem er ekki jákvæð slökkvar sjálfkrafa á geymslunni.
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: Kanna eða minnka rúmdina stöðbreytilega; þegar hámarki er farið yfir skilar hún lista yfir útskipt atriði í LRU-röð

### Lestr, rit og útrýming

- `get(key)` / `peek(key)` / `contains(key)`: Leita að innskráningum; aðeins `get` uppfærir nýjustu-notkunarröð
- `peek_mru()` / `peek_lru()`: Athuga fyrstu og síðustu innskráningu án þess að breyta röð
- `iter()`: Fer yfir lykil-gildipör frá nýjustu notkun til lengst ónotaðra
- `put(key, val)` / `get_or_insert(key, init)`: Skrifa eða gildisuppskurður; þegar geymsla er full skilar útrýmdu gömlu lykil-gildipari
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: Nákvæm útrýming, eyða einni innskráningu eða endurstilla innri geymslu

Gagnakerfi og prófanir sjást í [lru](https://atomgit.com/anydb/api/tree/main/lru).
