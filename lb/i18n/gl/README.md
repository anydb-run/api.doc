# lb

Biblioteca de algoritmos de equilibrado de carga e retroceso exponencial implementada puramente en MoonBit, sen dependencias externas, con soporte simultáneo para os obxectivos Native, Wasm-GC, Wasm e JS.

Extracción dos algoritmos de roldo ponderado suave, baralla aleatoria uniforme e ponderada, e retroceso exponencial truncado con jitter, sen vinculación ao reloio do sistema nin á fonte de azar, o que facilita as probas unitarias deterministas e a reutilización entre plataformas.

## Exemplo de uso

Introduce en `moon.pkg`:

```moonbit
import {
  "anydb/api/lb",
}
```

Configura o retroceso exponencial e o agasallador de roldo ponderado suave:

```moonbit
// Calcula o retardo da reconexión para o intento attempt, limitado por un tope e cunha estratexia de jitter aplicada
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Crea un agasallador de roldo ponderado suave baseado nos pesos
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Calcula in situ a orde de failover do corte de nodos candidatos
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algoritmos e características

- `Swrr` usa unha ruta rápida de roldo por cursor en tempo constante cando todos os pesos dos nodos son iguais; cando non son iguais, mantén unha distribución suave e evita rachas contínuas en nodos con peso alto
- `Swrr::order_subset`, `uniform_shuffle` e `weighted_shuffle` admiten todos a reordenación in situ baseada en intervalos de índices, sen asignación adicional de cortes
- `Backoff::delay_ms` usa operacións bit a bit para truncar o tope e aritmética de `Int64` para evitar desbordes de desprazamento, con soporte para jitter `None`, `Full` e `Equal`

## Descrición da interface

### Retroceso exponencial truncado

- `Jitter`: enumeración de modos de jitter (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: constrúe a configuración e calcula os milisegundos de retroceso

### Roldo ponderado suave e baralla

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: constrúe e reinicia o estado de agasallo
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: escolle o seguinte nodo ou establece unha secuencia de prioridade para o corte de candidatos
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: baralla uniforme e ponderada sen reposición

### Tipos de erro

- `LbError`: inclúe `InvalidBackoff` e `InvalidWeights`, e ofrece o método `message()`

O código fonte e as probas están en [lb](https://github.com/anydb-run/api/tree/main/lb).
