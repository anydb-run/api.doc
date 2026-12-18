# hix/bench

Kit de microbenchmarks e testes de desempenho de agendamento ponta a ponta para o framework RPC `hix`, abrangendo codificação/decodificação do protocolo de linha, codificação de cookies e distribuição de requisições concorrentes no servidor, com comparação contra a implementação de referência nativa em Rust `hix`.

Os componentes principais estão em [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) e [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Como executar

Executar os benchmarks de release em Native ou Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Executar a suíte completa de benchmarks em Native, Wasm-GC e no grupo de controle Rust, gerando um resumo:

```bash
bun ./hix/bench/script/run.js
```

## Itens avaliados

- `frame_encode_16` / `frame_encode_into_16`: codificação independente de quadros de resposta em lote e codificação com reutilização de buffer
- `frame_decode_16` / `frame_decode_view_16`: decodificação completa de quadros de resposta em lote e travessia por visualização sem cópia
- `call_li_roundtrip_8`: codificação/decodificação de `icode` para requisições em lote `CallLi` e verificação de parâmetros em ida e volta
- `b64url_roundtrip_64`: vazão de codificação/decodificação base64url para cookies de dispositivo
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: agendamento ponta a ponta para uma única chamada unária, chamadas em lote concorrentes e envio de fluxos no servidor
- `cookie_i_existing`: tempo total do link RPC com middleware `CookieI` montado e cookie de dispositivo válido transportado
