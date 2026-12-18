# lru

'n Hoëprestasie-generiese LRU-kasbibliotheek wat volledig in MoonBit geïmplementeer is en sowel Native as Wasm-GC-teikens ondersteun.

Dit gebruik 'n ontwerp wat 'n statiese indeksarray kombineer met 'n dubbelverbonde lys se indekse en 'n herwinningslys vir vrye gleuwe; ná opwarming vind lees-, skryf- en verdringingstake binne gemiddelde konstante tyd plaas sonder gereelde toewysing van nodusobjekte; wanneer items verdring, uitgevee of die kapasiteit verminder word, word sleutel-waardeverwysings outomaties skoongemaak sodat die GC dit betyds kan herwin.

## Gebruiksvoorbeeld

Voer dit in `moon.pkg` in:

```moonbit
import {
  "anydb/api/lru",
}
```

Skep 'n kas met vaste kapasiteit, verbeter trefgevolge deur navrae en reserweer eksplisiet verdringingsgleuwe:

```moonbit
// Skep 'n kas met 'n maksimum kapasiteit en skryf sleutel-waardepare in
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// 'n Tref tydens lees verskuif die item na die onlangs gebruikse einde; peek behou die oorspronklike volgorde
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Voordat 'n nuwe item ingeskryf word, kan die oudste ongebruikte item vooraf verdring word om die koste van eksterne skoonmaak saam te voeg
let pre_evict = cache.evict_if_full()
```

## Ontwerp en prestasie

- Die onderliggende implementering gebruik heelgetalindekse in plaas van hoopwyser om die dubbelverbonde lys te handhaaf, wat die druk op GC-skandering verminder en die kas se lokaliteit verbeter
- Die lys van vrye gleuwe, saam met die `Map[K, Int]`-indeks, verseker dat `get`, `put` en `remove` almal konstante tydkompleksiteit het
- Dit bied `evict_if_full()` en `pop_lru()`, wat toelaat dat hoërvlakkomponente (soos PostgreSQL se voorafgecompileerde statementkas) gelyktydig geslote statementberigte tydens verdringing saam met dieselfde netwerkronde kan saamvoeg
- Dit ondersteun dinamiese kapasiteitsaanpassing tydens uitvoering (`resize`) en 'n nulkapasiteitsmodus waarin die kas gedeaktiveer word

## Koppelvlakbeskrywing

### Skepping en kapasiteitsnavrae

- `Lru(capacity)`: Skep 'n kas volgens die maksimum aantal items; 'n nie-positiewe kapasiteit deaktiveer die kas outomaties
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: Vra die kapasiteit op of verklein dit dinamies; wanneer die maksimum oorskry word, word 'n lys van verdringde items volgens LRU-volgorde teruggegee

### Lees-, skryf- en verdringingstake

- `get(key)` / `peek(key)` / `contains(key)`: Vind 'n item; slegs `get` werk die onlangs gebruikse vol
- `peek_mru()` / `peek_lru()`：bekyk kop- en stertinskrywings sonder om die volgorde te verander
- `iter()`：deur sleutel-waardepare loop in die volgorde van mees onlangs gebruik tot lankst nie gebruik nie
- skryf in of stel lui in; gee die uitgeskakelde ou sleutel-waardepaar terug wanneer die kapasiteit vol is
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`：presies uitskakel, 'n enkele inskrywing verwyder of interne berging herstel

Sien [lru](https://atomgit.com/anydb/api/tree/main/lru) vir bronkode en toetse.
