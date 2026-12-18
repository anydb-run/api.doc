# lru

O bibliotecă LRU generică de înaltă performanță, implementată pur în MoonBit, care suportă simultan țintele Native și Wasm-GC.

Utilizează un design bazat pe un tablou de indici statici, indicii unei liste înlănțuite dublu legate și o listă înlănțuită pentru recuperarea sloturilor libere. După perioada de încălzire, operațiile de citire, scriere și eliminare se finalizează în timp constant amortizat, fără alocări frecvente de obiecte de tip nod; la eliminarea, ștergerea sau reducerea numărului de elemente, referințele la chei și valori sunt eliberate automat pentru a permite GC-ului să le recupereze prompt.

## Exemplu de utilizare

Importați în `moon.pkg`:

```moonbit
import {
  "anydb/api/lru",
}
```

Creați un cache cu capacitate fixă, promoveți ordinea la hit și rezervați explicit sloturi pentru eliminarea:

```moonbit
// Creați un cache cu o limită de capacitate și scrieți perechi cheie-valoare
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Citirea unui element existent îl mută la capătul recent utilizat, în timp ce `peek` menține ordinea inițială
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Înainte de a scrie un element nou, puteți elimina în prealabil elementul cel mai puțin utilizat pentru a centraliza costul curățării externe
let pre_evict = cache.evict_if_full()
```

## Design și performanță

- La nivel de bază, înlocuiește pointerii de heap cu indici întregi pentru a menține lista înlănțuită dublu legată, reducând presiunea asupra scanării GC și îmbunătățind localitatea cache-ului
- Combinarea listei înlănțuite a sloturilor libere cu indexul `Map[K, Int]` asigură că `get`, `put` și `remove` au toate o complexitate de timp constant
- Furnizează `evict_if_full()` și `pop_lru()`, permițând nivelului superior (cum ar fi cache-ul pentru instrucțiuni precompilate PostgreSQL) să combine mesajele de închidere a instrucțiunilor cu același round-trip de rețea atunci când are loc eliminarea
- Suportă ajustarea dinamică a capacității în timpul rulării (`resize`) și un mod de dezactivare la capacitate zero

## Descrierea interfeței

### Construcție și interogare a capacității

- `Lru(capacity)`: Construiește un cache pe baza numărului maxim de elemente; o capacitate zero sau negativă dezactivează automat comportamentul cache-ului
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: Interoghează sau reduce dinamic capacitatea; când se depășește limita, returnează o listă de elemente eliminate în ordinea LRU

### Operații de citire, scriere și eliminare

- `get(key)` / `peek(key)` / `contains(key)`: Caută elemente; doar `get` actualizează ordinea recent utilizată
- `peek_mru()` / `peek_lru()`: Vizualizează elementele de la început și de la sfârșit fără a modifica ordinea
- `iter()`: Parcurge perechile cheie-valoare în ordinea de la cel mai recent utilizat la cel mai puțin utilizat
- `put(key, val)` / `get_or_insert(key, init)`: Scrie sau inițialiază întârziat; când cache-ul este plin, returnează perechea cheie-valoare veche eliminată
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: Elimină cu precizie, șterge un singur element sau resetează stocarea internă

Codul sursă și testele sunt disponibile la [lru](https://atomgit.com/anydb/api/tree/main/lru).
