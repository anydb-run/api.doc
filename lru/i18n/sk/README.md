# lru

Vysokovýkonná generická knižnica LRU vyrovnávacej pamäte napísaná výlučne v MoonBit, podporujúca ciele Native aj Wasm-GC.

Využíva pole statických indexov v kombinácii s indexmi obojsmerne prepojeného zoznamu a zoznamom voľných pozícií pre opätovné použitie, po zahriatí prebiehajú čítanie, zápis aj vyradenie v amortizovanom konštantnom čase bez častého alokovania uzlových objektov; pri vyradení, odstránení alebo zmenšení počtu položiek sa automaticky uvoľňujú odkazy na kľúče a hodnoty, aby ich mohla GC včas zbierať.

## Príklad použitia

Importujte do `moon.pkg`:

```moonbit
import {
  "anydb/api/lru",
}
```

Vytvorenie vyrovnávacej pamäte s pevnou kapacitou, zvýšenie zásahov pri vyhľadávaní a explicitná rezervácia pozícií na vyradenie:

```moonbit
// Vytvorenie vyrovnávacej pamäte s maximálnou kapacitou a zápis párov kľúč–hodnota
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Zásah pri čítaní presunie položku na koniec poradí najnovšie použitých; peek zachováva pôvodné poradie
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Pred zápisom novej položky možno vopred vyradiť najdlhšie nepoužitú položku a spojiť externé čistenie do jedného kroku
let pre_evict = cache.evict_if_full()
```

## Návrh a výkon

- V spodnej vrstve nahrádza hromadové ukazovatele celočíselnými indexmi pri udržiavaní obojsmerne prepojeného zoznamu, čím znižuje záťaž skenovania GC a zlepšuje lokalitu prístupu do vyrovnávacej pamäte
- Zoznam voľných pozícií spolu s indexom `Map[K, Int]` zabezpečuje konštantnú časovú zložitosť operácií `get`, `put` a `remove`
- Poskytuje `evict_if_full()` a `pop_lru()`, ktoré umožňujú nadradenej vrstve (napr. vyrovnávaciu pamäť predkompilovaných príkazov PostgreSQL) pri vyradení súčasne zlúčiť správy o zatváraní príkazov do jedného sieťového cyklu
- Podporuje dynamickú zmenu kapacity počas behu (`resize`) aj režim deaktivácie pri nulovej kapacite

## Popis rozhrania

### Konštrukcia a zisťovanie kapacity

- `Lru(capacity)`: Vytvorí vyrovnávaciu pamäť s maximálnym počtom položiek; pri nekladnej kapacite sa správanie vyrovnávacej pamäte automaticky deaktivuje
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: Zisťujú kapacitu alebo ju dynamicky zmenšujú; pri prekročení horného limitu vrátia zoznam vyradených položiek v poradí LRU

### Operácie čítania, zápisu a vyradenia

- `get(key)` / `peek(key)` / `contains(key)`: Vyhľadajú položku; iba `get` aktualizuje poradie najnovšie použitých
- `peek_mru()` / `peek_lru()`: Zobrazia prvú alebo poslednú položku bez zmeny poradia
- `iter()`: Prechádza pármi kľúč–hodnota v poradí od najnovšie po najdlhšie nepoužité
- `put(key, val)` / `get_or_insert(key, init)`: Zápisujú údaje alebo oneskorene inicializujú položku; pri plnej kapacite vrátia vyradený starý pár kľúč–hodnota
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: Presné vyradenie, odstránenie jednej položky alebo vyn

Zdrojový kód a testy nájdete v [lru](https://atomgit.com/anydb/api/tree/main/lru).
