# ihash/bench

Suite de benchmark de hashing rápido não criptográfico e geração de fluxo de chaves, comparando o throughput do [ihash](https://github.com/anydb-run/api/tree/main/ihash) com o `Hasher` da biblioteca padrão do MoonBit e a implementação de referência em Rust.

## Como executar

Execute o benchmark de release em Native ou Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Execute o grupo de controle em Rust e a avaliação abrangente multi-alvo do MoonBit:

```bash
bun ./ihash/bench/script/run.js
```

Visualize ou gere gráficos SVG comparativos, além de executar a análise de desempenho:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Itens avaliados

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: comparação do throughput de resumo entre `@ihash.hash64` e o `Hasher` da biblioteca padrão para diferentes comprimentos de entrada em bytes
- `stream_1m`: throughput do `@ihash.Stream::fill` ao gerar continuamente 1 MiB de fluxo de chaves pseudoaleatórias
