# lru

MoonBit hutsean gauzatutako errendimendu handiko LRU cache generikoaren liburutegia, Native eta Wasm-GC helburuak biak onartzen dituena.

Indize estatikoak dituen arrayak, zerrenda bituzkoiaren indizeak eta hutsik dauden atalen birziklatze-zerrenda uztartzen ditu; berotze-fasearen ondoren, irakurketak, idazketak eta kanporaketak denbora konstante amortizatuan egiten dira, nodo-objektuen erreserba maizirik gabe. Atalak kanporatu, ezabatu edo murriztean, giltza-balio erreferentziak automatikoki husten dira, GCk garaiz birzikla dezan.

## Erabilera-adibidea

`moon.pkg` fitxategian sartu:

```moonbit
import {
  "anydb/api/lru",
}
```

Sortu edukiera finkoko cache bat, bilaketa-oharrak hobetu eta kanporatzeko atalak aurrez erreserbatu:

```moonbit
// Sortu edukiera-muga duen cache bat eta idatzi giltza-balio pareak
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Irakurketaren oharra elementua erabilien muturrera eramango du; peek-ek, berriz, jatorrizko ordena mantenduko du
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Elementu berria idatzi aurretik, aspaldien erabili gabeko elementuak aurrez kanporatu daitezke kanpoko garbiketa-kostuak bateratzeko
let pre_evict = cache.evict_if_full()
```

## Diseinua eta errendimendua

- Azpiko geruzak indize osoak erabiltzen ditu heap-erreferentzien ordez zerrenda bituzkoa mantentzeko; GCren eskaneatze-karga murrizten eta cachearen lokalitatea hobetzen du.
- Hutsik dauden atalen zerrendak eta `Map[K, Int]` indizeak elkarrekin jardunean, `get`, `put` eta `remove` operazioek denbora konstanteko konplexutasuna dute.
- `evict_if_full()` eta `pop_lru()` eskaintzen ditu; horri esker, goiko geruzek (adibidez, PostgreSQLren esaldi aurrekonpilatuen cacheak) kanporaketa gertatzen denean itzitako esaldien mezua sareko joan-etorri berean bateratu dezakete.
- Edukiera denboran dinamikoki aldatzea (`resize`) eta zero-edukierako desaktibazio-modua onartzen ditu.

## Interfazearen deskribapena

### Eraikuntza eta edukieraren bilaketa

- `Lru(capacity)`: cache bat sortzen du gehienezko elementu-kopuruaren arabera; edukiera positiboa ez bada, cachearen jokabidea automatikoki desgaitzen da.
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: edukiera kontsultatu edo dinamikoki murriztu; muga gainditzean, kanporatutako elementuen zerrenda itzultzen du LRU ordenan.

### Irakurketa, idazketa eta kanporaketa-operazioak

- `get(key)` / `peek(key)` / `contains(key)`: elementuak bilatzen ditu; `get`-ek soilik eguneratzen du erabilien ordena.
- `peek_mru()` / `peek_lru()`: hasierako eta azken elementuak ikusten ditu ordena aldatu gabe.
- `iter()`: giltza-balio pareak erabilienetik aspaldien erabili gabekora ordenatuz iteratzen ditu.
- `put(key, val)` / `get_or_insert(key, init)`: idatzi edo atzeratutako hasieraketa egiten du; edukiera beteta dagoenean, kanporatutako giltza-balio pare zaharra itzultzen du.
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: elementu zehatz bat kanporatu, elementu bakarra ezabatu edo barneko biltegia berrabiarazi.

Kode-iturria eta probak [lru](https://atomgit.com/anydb/api/tree/main/lru) helbidean daude.
