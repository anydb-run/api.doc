# lru

Altrendimenta ĝenerika LRU-kaŝmemora biblioteko tute realigita en MoonBit, subtenanta samtempe la celojn Native kaj Wasm-GC.

Ĝi uzas arĥitekturon kun statika indeksa tabelo, indeksoj de duoble ligita listo kaj ligita listo por reakiri liberajn lokojn; post varmigado, legado, skribado kaj elpelo okazas en amortizita konstanta tempo sen ofta kreado de nodaj objektoj, kaj dum elpelo aŭ forigo de eroj aŭ malpligrandigo de kapacito la referencoj al ŝlosiloj kaj valoroj aŭtomate vakiĝas, por ke GC povu ilin ĝustatempe reakiri.

## Ekzemplo de uzado

Importu ĝin en `moon.pkg`:

```moonbit
import {
  "anydb/api/lru",
}
```

Kreu kaŝmemoron kun fiksa kapacito, antaŭenigu trafitajn erojn per serĉado kaj eksplicite rezervu lokon por elpelo:

```moonbit
// Kreu kaŝmemoron kun maksimuma kapacito kaj skribu ŝlosil-valorajn parojn
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Sukcesa legado movas ĝin al la plej ĵuse uzata ekstremo, dum peek konservas la originalan ordon
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Antaŭ skribo de nova ero oni povas anticipe elpeli la plej longe neuzatan eron por kunigi la eksteran purigkoston
let pre_evict = cache.evict_if_full()
```

## Dezajno kaj rendimento

- La interna tavolo administras la duoble ligitan liston per entjeraj indeksoj anstataŭ indikiloj al amasmemoro, tiel reduktante la skanŝarĝon de GC kaj plibonigante la kaŝmemoran lokecon
- La ligita listo de liberaj lokoj kunlaboras kun la indekso `Map[K, Int]`, tiel ke `get`, `put` kaj `remove` ĉiuj havas konstantan tempokompleksecon
- Ĝi provizas `evict_if_full()` kaj `pop_lru()`, permesante al supera tavolo (ekzemple al kaŝmemoro de antaŭkompilitaj PostgreSQL-instrukcioj) dum elpelo sinkrone enmeti mesaĝojn por fermi instrukciojn en la saman retan vojaĝon tien kaj reen
- Ĝi subtenas dinamikan ŝanĝadon de kapacito dum funkciado (`resize`) kaj reĝimon de nula kapacito por malŝalti la kaŝmemoron

## Priskribo de la interfaco

### Konstruado kaj kapacitaj informpetoj

- `Lru(capacity)`: konstruas kaŝmemoron laŭ la maksimuma nombro da eroj, kaj nepozitiva kapacito aŭtomate malŝaltas la kaŝmemoran funkciadon
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: informpetoj pri kapacito aŭ ĝia dinamika malpligrandigo; ĉe supero de la limo, la elpelitaj eroj estas redonataj kiel listo laŭ LRU-ordo

### Legado, skribado kaj elpelo

- `get(key)` / `peek(key)` / `contains(key)`: serĉas erojn; nur `get` ĝisdatigas la ordon laŭ lasta uzado
- `peek_mru()` / `peek_lru()`: montras la unuan kaj lastan erojn sen ŝanĝi la ordon
- `iter()`: iteracias tra ŝlosil-valoraj paroj laŭ ordo de la plej ĵuse uzata ĝis la plej longe neuzata
- `put(key, val)` / `get_or_insert(key, init)`: skribas aŭ inicialigas prokraste, kaj kiam la kapacito estas plena, redonas la elpelitan malnovan ŝlosil-valoran paron
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: precize elpelas, forigas unu eron aŭ nuligas la internan konservejon

La fontkodo kaj testoj troviĝas ĉe [lru](https://atomgit.com/anydb/api/tree/main/lru).
