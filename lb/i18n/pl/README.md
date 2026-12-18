# lb

Biblioteka algorytmów równoważenia obciążenia i wykładniczego powrotu do normy, zaimplementowana w czystym MoonBicie, bez zewnętrznych zależności; obsługuje jednocześnie cele Native, Wasm-GC, Wasm i JS.

Wyodrębniono algorytmy gładkiego ważonego okrążania, przetasowania o równym prawdopodobieństwie i ważonego losowego przetasowania oraz obciętego wykładniczego powrotu do normy z dżitterem; nie są one powiązane z zegarem systemowym ani źródłem losowości, co ułatwia deterministyczne testy jednostkowe i wieloplatformowe ponowne wykorzystanie.

## Przykład użycia

Importuj w pliku `moon.pkg`:

```moonbit
import {
  "anydb/api/lb",
}
```

Skonfiguruj wykładniczy powrót do normy oraz harmonogramer gładkiego ważonego okrążania:

```moonbit
// Oblicza opóźnienie przy próbie ponownego połączenia o numerze `attempt`, z górnym limitem i zastosowaniem strategii dżittera
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Tworzy harmonogramer gładkiego ważonego okrążania na podstawie wag
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Oblicza w miejscu kolejność failover dla wycinka węzłów kandydujących
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algorytmy i funkcjonalności

- `Swrr` przy równych wagach wszystkich węzłów wykorzystuje szybką ścieżkę okrążania z licznikiem o stałym czasie wykonania; przy nierównych wagach zachowuje gładki rozkład, zapobiegając seryjnym obciążeniom węzłów o wysokich wagach
- `Swrr::order_subset`, `uniform_shuffle` oraz `weighted_shuffle` obsługują przetasowanie w miejscu na podstawie przedziału indeksów, bez dodatkowego alokowania wycinków
- `Backoff::delay_ms` wykorzystuje operacje bitowe do obcięcia górnego limitu oraz arytmetykę `Int64`, aby zapobiec przepełnieniu przy przesuwaniu bitów; obsługuje dżitter `None`, `Full` i `Equal`

## Opis interfejsu

### Obcięty wykładniczy powrót do normy

- `Jitter`: wyliczenie trybów dżittera (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: tworzy konfigurację i oblicza opóźnienie w milisekundach

### Gładkie ważone okrążanie i przetasowanie

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: tworzy i resetuje stan harmonogramu
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: wybiera następny węzeł lub ustala kolejność priorytetów dla wycinka kandydatów
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: przetasowanie bez zwracania, odpowiednio o równych wagach i z wagami

### Typy błędów

- `LbError`: zawiera `InvalidBackoff` i `InvalidWeights`, udostępnia metodę `message()`

Kod źródłowy i testy znajdują się w [lb](https://github.com/anydb-run/api/tree/main/lb).
