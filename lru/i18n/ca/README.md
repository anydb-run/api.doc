# lru

Llibraria de cau LRU genèric d'alt rendiment implementada íntegrament en MoonBit, amb suport simultani per a les dianas Native i Wasm-GC.

Disseny basat en un tauler d'índexos estàtics combinat amb índexos de llista doblement enllaçada i una llista de recollida d'espais lliures; després de l'escalfament, les operacions de lectura, escriptura i eliminació es completen en temps constant amortitzat, sense assignacions freqüents d'objectes de node; en eliminar, suprimir o reduir entrades, es buiden automàticament les referències de clau i valor perquè el GC les reculli de seguida.

## Exemples d'ús

Importeu-ho a `moon.pkg`:

```moonbit
import {
  "anydb/api/lru",
}
```

Creeu un cau de capacitat fixa, consulteu l'apropament de l'encert i reserveu explícitament espais per a l'eliminació:

```moonbit
// Crea un cau amb límit de capacitat i hi escriu parells clau-valor
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Una lectura que encerta el mou cap a l'extrem d'ús més recent, mentre que `peek` manté l'ordre original
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Abans d'escriure un element nou, es pot eliminar prèviament l'entrada menys recent per a consolidar el cost de neteja externa
let pre_evict = cache.evict_if_full()
```

## Disseny i rendiment

- A baix nivell, els índexs enters substitueixen els apunts del heap per mantenir la llista doblement enllaçada, reduint la pressió d'escaneig del GC i millorant la localitat del cau.
- La llista d'espais lliures, juntament amb l'índex `Map[K, Int]`, fa que `get`, `put` i `remove` tinguin complexitat temporal constant.
- Proporciona `evict_if_full()` i `pop_lru()`, que permeten a les capes superiors (com el cau d'instruccions precompilades de PostgreSQL) sincronitzar i consolidar els missatges de tancament d'instruccions en el mateix viatge de xarxa quan es produeix una eliminació.
- Admet ajust dinàmic de capacitat en temps d'execució (`resize`) i un mode de desactivació amb capacitat nul·la.

## Documentació de la interfície

### Construcció i consulta de capacitat

- `Lru(capacity)`: construeix el cau segons el nombre màxim d'entrades; una capacitat no positiva desactiva automàticament el comportament del cau.
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: consulta o redueix dinàmicament la capacitat; en superar el límit, retorna una llista d'entrades eliminades segons l'ordre LRU.

### Operacions de lectura, escriptura i eliminació

- `get(key)` / `peek(key)` / `contains(key)`: cerquen una entrada; només `get` actualitza l'ordre d'ús més recent.
- `peek_mru()` / `peek_lru()`: visualitzen l'entrada del cap o de la cua sense modificar l'ordre.
- `iter()`: recorre els parells clau-valor de l'ús més recent al menys recent.
- `put(key, val)` / `get_or_insert(key, init)`: escriuen o inicialitzen de manera diferida; quan el cau és ple, retornen el vell parell clau-valor eliminat.
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: eliminació precisa, supressió d'una sola entrada o reinicialització de l'emmagatzematge intern.

El codi font i les proves es troben a [lru](https://atomgit.com/anydb/api/tree/main/lru).
