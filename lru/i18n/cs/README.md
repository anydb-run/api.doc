# lru

Vysokovýkonná knihovna generické LRU mezipaměti implementovaná čistě v MoonBitu, podporující cíle Native i Wasm-GC.

Využívá návrh se statickým indexovým polem v kombinaci s indexy dvojitě spojeného seznamu a recyklačním seznamem volných slotů; po zahřátí probíhají čtení, zápis i vyřazování v amortizovaně konstantním čase a bez časté alokace objektů uzlů; při vyřazení, odstranění nebo zmenšení kapacity se automaticky uvolní reference na klíče a hodnoty, aby je GC mohla včas uvolnit.

## Příklady použití

Importujte v `moon.pkg`:

```moonbit
import {
  "anydb/api/lru",
}
```

Vytvoření mezipaměti s pevnou kapacitou, povýšení při zásahu dotazu a explicitní rezervace slotů pro vyřazení:

```moonbit
// Vytvoření mezipaměti s maximální kapacitou a zápis párů klíč–hodnota
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Čtení se zásahem přesune položku na konec nejnověji použitých; peek zachová původní pořadí
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Před zápisem nové položky lze předem vyřadit nejdéle nepoužitou položku a sloučit tak náklady na externí úklid
let pre_evict = cache.evict_if_full()
```

## Návrh a výkon

- V podkladu udržuje dvojitě spojený seznam pomocí celočíselných indexů místo ukazatelů na haldu, čímž snižuje zátěž skenování GC a zlepšuje lokalitu mezipaměti
- Seznam volných slotů ve spolupráci s indexem `Map[K, Int]` zajišťuje, že `get`, `put` i `remove` mají konstantní časovou složitost
- Poskytuje `evict_if_full()` a `pop_lru()`, které umožňují nadřazené vrstvě (např. mezipaměti připravených příkazů PostgreSQL) při vyřazení synchronně sloučit zprávy o zavření příkazů do téhož síťového obratu tam a zpět
- Podporuje dynamickou úpravu kapacity za běhu (`resize`) a režim vypnutí při nulové kapacitě

## Popis rozhraní

### Konstrukce a dotazy na kapacitu

- `Lru(capacity)`: Sestaví mezipaměť podle maximálního počtu položek; nekladná kapacita automaticky vypne chování mezipaměti
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: Dotazují se na kapacitu nebo ji dynamicky zmenšují; při překročení limitu vrátí seznam vyřazených položek v pořadí LRU

### Operace čtení, zápisu a vyřazování

- `get(key)` / `peek(key)` / `contains(key)`: Vyhledávají položky; pouze `get` aktualizuje pořadí nejnověji použitých
- `peek_mru()` / `peek_lru()`: Zobrazí položky na začátku a konci řady beze změny pořadí
- `iter()`: Prochází páry klíč–hodnota v pořadí od nejnověji použité po nejdéle nepoužitou položku
- `put(key, val)` / `get_or_insert(key, init)`: Zapisují nebo odloženě inicializují; je-li kapacita plná, vrátí vyřazený starý pár klíč–hodnota
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: Přesné vyřazení, odstranění jedné položky nebo reset interního úložiště

Zdrojový kód a testy najdete v [lru](https://atomgit.com/anydb/api/tree/main/lru).
