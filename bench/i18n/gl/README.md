# bench

Biblioteca auxiliar de microbenchmarks de rendemento compartida entre subpaquetes, que fornece un temporizador de mediana adaptativo, un construtor de datos de proba determinísticos e ferramentas de formato de métricas en JSON, con soporte para Native, Wasm, Wasm-GC e JS.

## Exemplos de uso

Importa en `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Usa o temporizador de mediana adaptativo para medir a duración dos núcleos síncronos e asíncronos e emitir métricas estruturadas unificadas:

```moonbit
// Preparar a fatía de entrada determinística e executar a cronometaxe do microbenchmark adaptativo
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Emitir as métricas en JSON no formato de throughput de bytes
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Descrición da interfaz

### Cronometaxe de mediana adaptativa

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: calibra o número de iteracións mediante un único exercicio previo ou un orzamento de tempo e devolve `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: mide os microsegundos de mediana por rodada para cargas de traballo asíncronas

### Datos determinísticos e métricas en JSON

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: xera secuencias pseudorandomas de bytes reproducibles entre microbenchmarks
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: constrúe obxectos JSON estándar de resultados de benchmark

Para o código fonte e as probas, consulta [bench](https://atomgit.com/anydb/api/tree/main/bench).
