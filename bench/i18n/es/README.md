# bench

Biblioteca auxiliar de microbenchmarking de rendimiento compartida entre subpaquetes, que proporciona un temporizador de mediana adaptativo, generadores de datos de prueba deterministas y herramientas de formato de métricas JSON, compatible con objetivos Native, Wasm, Wasm-GC y JS.

## Ejemplo de uso

Importar en `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Utilice el temporizador de mediana adaptativo para medir el tiempo de ejecución de kernels síncronos y asíncronos, y generar métricas estructuradas unificadas:

```moonbit
// Preparar una porción de entrada determinista y ejecutar la medición de microbenchmark adaptativa
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Generar métricas JSON en formato de rendimiento por bytes
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Descripción de la interfaz

### Medición de mediana adaptativa

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: calibra el número de iteraciones mediante un calentamiento único o un presupuesto de tiempo y devuelve `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: mide el tiempo medio en microsegundos por ronda de cargas de trabajo asíncronas

### Datos deterministas y métricas JSON

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: genera secuencias de bytes pseudoaleatorias reproducibles entre pruebas de benchmark
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: construye objetos JSON de resultados de benchmark estándar

El código fuente y las pruebas se encuentran en [bench](https://atomgit.com/anydb/api/tree/main/bench).
