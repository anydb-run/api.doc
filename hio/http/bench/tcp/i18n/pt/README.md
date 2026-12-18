# http/bench/tcp

Benchmark de comparação de throughput do servidor TCP de loopback HTTP/1.1: sob o mesmo teste de estresse concorrente no loopback local, compara o desempenho do servidor desenvolvido internamente [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) com o oficial `moonbitlang/core/async/http`.

Para microbenchmarks em nível de memória, consulte [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Como executar

Este benchmark suporta apenas o alvo Native e pode ser executado diretamente ou gerar a comparação de throughput por meio de um script de agregação:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Itens avaliados

- `tcp_get_c1_300`: solicitações contínuas de `GET /health` por meio de uma única conexão persistente
- `tcp_get_c16_1600`: solicitações de `GET /health` por meio de múltiplas conexões persistentes concorrentes
- `tcp_put128_c16_1600`: solicitações de eco `PUT /echo` com payload de 128 bytes por meio de múltiplas conexões persistentes concorrentes
