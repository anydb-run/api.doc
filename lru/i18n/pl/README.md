# lru

Wysokowydajna generyczna pamięć podręczna LRU zaimplementowana w czystym MoonBit, obsługująca zarówno cele Native, jak i Wasm-GC.

Projekt opiera się na statycznej tablicy indeksów w połączeniu z indeksami podwójnie połączonej listy oraz liście wolnych slotów przeznaczonych do ponownego wykorzystania. Po fazie wstępnej inicjalizacji operacje odczytu, zapisu i usuwania wykonują się w amortyzowanym czasie stałym, bez częstego alokowania obiektów węzłów; w przypadku usunięcia, wygaśnięcia lub zmniejszenia pojemności automatycznie zwalniane są referencje do kluczy i wartości, co umożliwia mechanizmowi GC ich terminowe odzyskanie.

## Przykład użycia

Importuj w `moon.pkg`:

```moonbit
import {
  "anydb/api/lru",
}
```

Utworzenie pamięci podręcznej o stałej pojemności, poprawa trafień odczytu oraz jawne zarezerwowanie slotów do usunięcia:

```moonbit
// Utworzenie pamięci podręcznej z górnym limitem pojemności i zapisanie par klucz-wartość
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Trafienie odczytu przenosi element na koniec listy (najnowsze użycie), natomiast `peek` zachowuje obecną kolejność
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Przed zapisaniem nowego elementu można uprzednio usunąć najdłużej nieużywany wpis, aby połączyć koszty zewnętrznego czyszczenia
let pre_evict = cache.evict_if_full()
```

## Projekt i wydajność

- Warstwa niższa utrzymuje podwójnie połączoną listę za pomocą indeksów całkowitoliczbowych zamiast wskaźników na stercie, co zmniejsza obciążenie skanowania przez GC i poprawia lokalność pamięci podręcznej
- Lista wolnych slotów we współpracy z indeksem `Map[K, Int]` sprawia, że operacje `get`, `put` i `remove` mają stałą złożoność czasową
- Udostępnia `evict_if_full()` i `pop_lru()`, co umożliwia warstwom wyższym (np. pamięci podręcznej instrukcji prekompilowanych PostgreSQL) jednoczesne łączenie komunikatów o zamknięciu instrukcji w ramach tego samego cyklu sieciowego w momencie usunięcia elementów
- Obsługuje dynamiczną zmianę pojemności w czasie wykonania (`resize`) oraz tryb wyłączenia przy zerowej pojemności

## Opis interfejsu

### Konstruowanie i sprawdzanie pojemności

- `Lru(capacity)`: Tworzy pamięć podręczną o maksymalnej liczbie wpisów określonej przez `capacity`. Niepozytywna wartość pojemności automatycznie wyłącza działanie pamięci podręcznej
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: Sprawdzają pojemność lub dynamicznie ją zmniejszają. W przypadku przekroczenia limitu zwracają listę usuniętych wpisów w kolejności LRU

### Operacje odczytu, zapisu i usuwania

- `get(key)` / `peek(key)` / `contains(key)`: Wyszukują wpis; tylko `get` aktualizuje kolejność ostatniego użycia
- `peek_mru()` / `peek_lru()`: Wyświetlają odpowiednio pierwszy i ostatni wpis bez zmiany kolejności
- `iter()`: Iteruje po parach klucz-wartość w kolejności od najnowszego do najstarszego użycia
- `put(key, val)` / `get_or_insert(key, init)`: Zapisują dane lub inicjują je opóźnionym wywołaniem; w przypadku pełnej pamięci podręcznej zwracają usuniętą starą parę klucz-wartość
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`：precyzyjna ewikcja, usunięcie pojedynczego wpisu lub resetowanie pamięci wewnętrznej

Kod źródłowy i testy dostępne w [lru](https://atomgit.com/anydb/api/tree/main/lru).
