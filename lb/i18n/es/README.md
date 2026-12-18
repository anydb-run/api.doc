# lb

Biblioteca de algoritmos de equilibrado de carga y retroceso exponencial implementada íntegramente en MoonBit, sin dependencias externas, compatible con los objetivos Native, Wasm-GC, Wasm y JS.

Extrae los algoritmos de muestreo ponderado suavizado, barajeo aleatorio uniforme y ponderado, y retroceso exponencial truncado con jitter; no depende del reloj del sistema ni de fuentes de aleatoriedad, lo que facilita pruebas unitarias deterministas y reutilización multiplataforma.

## Ejemplos de uso

Importar en `moon.pkg`:

```moonbit
import {
  "anydb/api/lb",
}
```

Configurar el retroceso exponencial y el programador de muestreo ponderado suavizado:

```moonbit
// Calcula el retardo de la reintento correspondiente a attempt, limitado por un máximo y sujeto a la estrategia de jitter
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Crea un programador de muestreo ponderado suavizado según los pesos
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Calcula in situ el orden de conmutación por avería de la sección de nodos candidatos
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algoritmos y características

- `Swrr` recorre la vía rápida de muestreo por cursor en tiempo constante cuando todos los nodos tienen el mismo peso; en caso de pesos no uniformes, mantiene una distribución suave para evitar ráfagas consecutivas en los nodos de mayor peso
- `Swrr::order_subset`, `uniform_shuffle` y `weighted_shuffle` permiten reordenar in situ a partir de intervalos de índices, sin asignar secciones adicionales
- `Backoff::delay_ms` emplea operaciones bit a bit para truncar el límite superior y aritmética con `Int64` para evitar desbordamientos por desplazamiento; admite los modos de jitter `None`, `Full` y `Equal`

## Descripción de las interfaces

### Retroceso exponencial truncado

- `Jitter`: enumeración de modos de jitter (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: construye la configuración y calcula el retardo en milisegundos

### Muestreo ponderado suavizado y barajeo

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: construye y reinicia el estado del programador
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: selecciona el siguiente nodo o establece el orden de prioridad de la sección de candidatos
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: barajean sin reemplazo, con pesos uniformes o ponderados

### Tipos de error

- `LbError`: incluye `InvalidBackoff` y `InvalidWeights`, y proporciona el método `message()`

El código fuente y las pruebas se encuentran en [lb](https://github.com/anydb-run/api/tree/main/lb).
