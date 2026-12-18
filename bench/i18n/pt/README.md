# bench

Biblioteca auxiliar de microbenchmarks de desempenho compartilhada entre subpacotes, fornecendo temporizador de mediana adaptativo, construtor de dados de teste determinísticos e ferramenta de formatação de métricas em JSON, com suporte a alvos Native, Wasm, Wasm-GC e JS.

## Exemplos de uso

Importe em `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Use o temporizador de mediana adaptativo para medir o tempo de execução do kernel em modos síncrono e assíncrono, e gere métricas estruturadas unificadas:

```moonbit
// Prepare fatias de entrada determinísticas e execute a temporização de microbenchmark adaptativa
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Gere métricas em JSON no formato de vazão em bytes
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Documentação da API

### Temporização de mediana adaptativa

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: calibra o número de iterações por meio de uma única fase de aquecimento ou de um orçamento de tempo, retornando `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: mede o tempo em microssegundos da mediana por rodada para cargas de trabalho assíncronas

### Dados determinísticos e métricas em JSON

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: gera sequências de bytes pseudorrandômicas reproduzíveis entre diferentes benchmarks
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: constrói objetos JSON padrão para resultados de benchmark

O código-fonte e os testes estão em [bench](https://atomgit.com/anydb/api/tree/main/bench).
