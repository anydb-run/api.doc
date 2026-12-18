# lru

Biblioteca de caché LRU genérica de alto rendimiento implementada íntegramente en MoonBit, compatible tanto con el objetivo Native como con Wasm-GC.

Emplea un diseño que combina un array de índices estáticos con índices de lista doblemente enlazada y una lista de recuperación de ranuras libres; tras el calentamiento, las lecturas, escrituras y eliminaciones se completan en tiempo constante amortizado y sin asignaciones frecuentes de objetos nodo; al eliminar, suprimir o reducir entradas, se vacían automáticamente las referencias a claves y valores para que el GC las recupere a tiempo.

## Ejemplo de uso

Importar en `moon.pkg`:

```moonbit
import {
  "anydb/api/lru",
}
```

Crear una caché de capacidad fija, mejorar el orden por acierto en la consulta y reservar explícitamente ranuras para la eliminación:

```moonbit
// Crear una caché con límite de capacidad y escribir pares clave-valor
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Un acierto de lectura lo mueve al extremo de uso más reciente; peek mantiene el orden original
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Antes de escribir un nuevo elemento, se puede eliminar previamente el más antiguo para agrupar el coste de limpieza externa
let pre_evict = cache.evict_if_full()
```

## Diseño y rendimiento

- En la capa inferior, se utilizan índices enteros en lugar de punteros de heap para mantener la lista doblemente enlazada, lo que reduce la presión de escaneo del GC y mejora la localidad de la caché
- La lista de ranuras libres, junto con el índice `Map[K, Int]`, hace que `get`, `put` y `remove` tengan complejidad temporal constante
- Ofrece `evict_if_full()` y `pop_lru()`, lo que permite a la capa superior (como la caché de sentencias preparadas de PostgreSQL) agrupar el mensaje de cierre de sentencia con la eliminación en el mismo viaje de ida y vuelta de red
- Admite el ajuste dinámico de la capacidad en tiempo de ejecución (`resize`) y un modo de desactivación con capacidad cero

## Descripción de la interfaz

### Construcción y consulta de capacidad

- `Lru(capacity)`: Construye la caché según el número máximo de entradas; una capacidad no positiva desactiva automáticamente el comportamiento de la caché
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: Consultan o reducen dinámicamente la capacidad; si se supera el límite, devuelve una lista de entradas eliminadas en orden LRU

### Operaciones de lectura, escritura y eliminación

- `get(key)` / `peek(key)` / `contains(key)`: Buscan entradas; solo `get` actualiza el orden de uso más reciente
- `peek_mru()` / `peek_lru()`: Muestran las entradas de la cabeza y la cola sin alterar el orden
- `iter()`: Recorre los pares clave-valor desde el de uso más reciente hasta el más antiguo
- `put(key, val)` / `get_or_insert(key, init)`: Escribe o inicializa de forma diferida; cuando la capacidad está llena, devuelve el par clave-valor antiguo que fue eliminado
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: Eliminan con precisión, borran una única entrada o reinician el almacenamiento interno

El código fuente y las pruebas están disponibles en [lru](https://atomgit.com/anydb/api/tree/main/lru).
