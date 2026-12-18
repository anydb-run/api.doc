# lru

Pirtûkxaneyeke LRU ya gelemperî ya bi performansa bilind ku bi temamî bi MoonBit hatiye pêkanîn, û hem armancên Native û hem jî Wasm-GC piştgirî dike.

Sêwiraneke bi rêzika îndeksan a statîk re, digel îndeksên zincîra dualî û zincîra vegerandina cihên vala tê bikaranîn; piştî germkirinê, xwendin, nivîsandin û derxistin hemû di dema domdar a navîn de temam dibin û veqetandina pirzêde ya objeyên girêkan çênabe; dema hêman tên derxistin, jêbirin an kêmkirina kapasîteyê, referansên mifte û nirxan bixweber têne valakirin da ku GC di wextê xwe de wan vegerîne.

## Mînaka bikaranînê

Di `moon.pkg` de bixe nav:

```moonbit
import {
  "anydb/api/lru",
}
```

Cachingeke bi kapasîteya diyarkirî ava bike, serkeftina lêpirsînê bi pêş ve bibe û bi awayekî eşkere cihên derxistinê veqetîne:

```moonbit
// Cachingeke bi sînorê kapasîteya jorîn ava bike û cotên mifte-nirx binivîse
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Xwendina serkeftî wê bibe aliyê herî nû yê bikaranînê, lê `peek` rêza berê diparêze
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Berî nivîsandina hêmaneke nû, dikare hêmana herî kevn a nebikaranbar pêşwext bê derxistin da ku lêçûnên paqijkirina derveyî bên yekkirin
let pre_evict = cache.evict_if_full()
```

## Sêwiran û performans

- Di qata binîn de, li şûna nîşanderên heapê îndeksên hejmarî têne bikaranîn da ku zincîra dualî were parastin; ev barê skanîkirina GC kêm dike û cîhbûna cachingê baştir dike
- Zincîra cihên vala bi îndeksa `Map[K, Int]` re têkildar dibe, ji ber vê yekê `get`, `put` û `remove` hemû xwedî tevliheviya demê ya domdar in
- `evict_if_full()` û `pop_lru()` pêşkêş dike, da ku qata jorîn (wek cachinga daxuyaniyên pêşçêkirî ya PostgreSQL) dema derxistinê çêdibe, peyama girtina daxuyaniyê bi heman gera torê re bi awayekî hevdem bike yek
- Guherandina dînamîk a kapasîteyê di dema xebitandinê de (`resize`) û moda neçalakkirî ya bi kapasîteya sifir piştgirî dike

## Ravekirina navberê

### Avakirin û lêpirsîna kapasîteyê

- `Lru(capacity)`: Cachingê li gorî hejmara herî zêde ya hêmanan ava dike; kapasîteya nepozîtîf bixweber reftara cachingê digire
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: Kapasîteyê dipirse an bi awayekî dînamîk kêm dike; dema ji sînorê derbas dibe, lîsteya hêmanên derxistî li gorî rêza LRU vedigerîne

### Karûbarên xwendin-nivîsandin û derxistinê

- `get(key)` / `peek(key)` / `contains(key)`: Hêmanan digere; tenê `get` rêza herî nû ya bikaranînê rojane dike
- `peek_mru()` / `peek_lru()`: Hêmanên serî û dawiyê dibîne bêyî guherandina rêzê
- `iter()`: Li gorî rêza ji herî nû heta herî kevn a nebikaranbar, cotên mifte-nirx dorpêç dike
- `put(key, val)` / `get_or_insert(key, init)`: Dinivîse an destpêkirina dereng dike; dema kapasîte tijî be, cotê mifte-nirxê kevn ê derxistî vedigerîne
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: Bi awayekî rast derdixe, hêmaneke yekane jêdibe an depoya hundirîn ji nû ve saz dike

Koda çavkaniyê û ceribandin li [lru](https://atomgit.com/anydb/api/tree/main/lru) binihêre.
