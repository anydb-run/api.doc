# lru

Tisztán MoonBitben megvalósított, nagy teljesítményű, generikus LRU-gyorsítótárkönyvtár, amely Native és Wasm-GC célplatformokat egyaránt támogat.

Statikus indextömböt, kétirányú listaindexeket és szabad helyek újrahasznosítására szolgáló láncolatot alkalmazó kialakítást használ; bemelegítés után az olvasás, az írás és a kiszorítás amortizált konstans időben történik, gyakori csomópontobjektum-allokáció nélkül. Az elemek kiszorításakor, törlésekor vagy a kapacitás csökkentésekor automatikusan törli a kulcs- és értékhivatkozásokat, hogy a GC időben vissza tudja nyerni a memóriát.

## Használati példa

Importálás a `moon.pkg` fájlban:

```moonbit
import {
  "anydb/api/lru",
}
```

Rögzített kapacitású gyorsítótár létrehozása, a lekérdezési találatok előresorolása, valamint kiszorítási helyek explicit előre lefoglalása:

```moonbit
// Rögzített maximális kapacitású gyorsítótár létrehozása és kulcs-érték párok beírása
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Az olvasási találat az elemet a legutóbb használt végére helyezi, a peek viszont változatlanul hagyja a sorrendet
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Új elem beírása előtt előre kiszorítható a legrégebben nem használt elem, így a külső tisztítás költsége összevonható
let pre_evict = cache.evict_if_full()
```

## Tervezés és teljesítmény

- Az alsó réteg a kétirányú lista kezeléséhez halommutatók helyett egész számú indexeket használ, csökkentve a GC vizsgálati terhelését és javítva a gyorsítótár-lokalitást
- A szabad helyek láncolata és a `Map[K, Int]` index együtt biztosítja, hogy a `get`, a `put` és a `remove` műveletek időbonyolultsága konstans legyen
- Az `evict_if_full()` és a `pop_lru()` lehetővé teszi, hogy a felsőbb réteg — például a PostgreSQL előkészített utasításainak gyorsítótára — a kiszorításkor az utasításlezáró üzeneteket egyetlen hálózati körforgásban vonja össze
- Támogatja a kapacitás futásidőben történő dinamikus módosítását (`resize`) és a nulla kapacitású letiltási módot

## Interfészek leírása

### Létrehozás és kapacitáslekérdezés

- `Lru(capacity)`: a megadott maximális elemszámmal hozza létre a gyorsítótárat; nem pozitív kapacitás esetén a gyorsítótárazás automatikusan kikapcsol
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: a kapacitás lekérdezése vagy dinamikus csökkentése; a határ túllépésekor a kiszorított elemek listáját adja vissza LRU-sorrendben

### Olvasási, írási és kiszorítási műveletek

- `get(key)` / `peek(key)` / `contains(key)`: elemek keresése; csak a `get` frissíti a legutóbbi használat sorrendjét
- `peek_mru()` / `peek_lru()`: a lista elején és végén lévő elem megtekintése a sorrend módosítása nélkül
- `iter()`: a kulcs-érték párokon a legutóbb használttól a legrégebben nem használt felé haladva iterál
- `put(key, val)` / `get_or_insert(key, init)`: beírás vagy késleltetett inicializálás; tele gyorsítótár esetén a kiszorított régi kulcs-érték párt adja vissza
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: pontos kiszorítás, egyetlen elem törlése vagy a belső tároló alaphelyzetbe állítása

A forráskód és a tesztek itt találhatók: [lru](https://atomgit.com/anydb/api/tree/main/lru).
