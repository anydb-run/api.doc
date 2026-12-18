# http/bench

Kit de microbenchmark para componentes básicos do protocolo HTTP, pipeline de middlewares e serviços de pipeline HTTP/1.1, medindo o tempo de análise de cabeçalhos de requisição, distribuição de roteamento e processamento de conexões de pipeline de memória.

Abrange [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) e [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); para comparação real com TCP de loopback, consulte [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Como executar

Execute o microbenchmark HTTP de nível de memória sob Native ou Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Execute com um único comando os microbenchmarks Native e Wasm-GC, além do teste comparativo com TCP de loopback:

```bash
bun ./http/bench/script/run.js
```

## Itens avaliados

- `headers_get_set_64`: operações de consulta, definição e exclusão insensíveis a maiúsculas e minúsculas em `Headers`
- `cookie_get_multi_64`: `@base.cookie_get` extrai campos específicos de um cabeçalho de requisição `Cookie` com múltiplos pares chave-valor
- `router_mw_put_16`: distribuição de roteamento `PUT` pelo `Router` através da pilha de middlewares `Cors`, `RealIp` e `TraceLog`
- `h1_pipe_get_20` / `h1_pipe_put_10`: `@h1.serve_conn` processa requisições HTTP/1.1 em pipeline `GET` e `PUT` sobre um pipeline de memória
