# blake3/bench

Suite de benchmarks de desempenho para hash criptográfico BLAKE3 e fusão de subárvores por blocos, medindo a vazão entre alvos e comparando com as bibliotecas oficiais de Rust `blake3` e `b3_tree`.

A biblioteca principal está em [blake3](https://github.com/anydb-run/api/tree/main/blake3), e a ferramenta de benchmark genérica está em [bench](https://github.com/anydb-run/api/tree/main/bench).

## Como executar

Execute o benchmark de release em Native ou Wasm-GC (gera métricas em JSON):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Execute o grupo de controle em Rust e a avaliação abrangente entre alvos em MoonBit:

```bash
bun ./blake3/bench/script/run.js
```

Visualize localmente ou gere gráficos comparativos em SVG, além de executar amostragem de hotspots e análise WAT:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Itens avaliados

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: vazão de resumo único de `@blake3.hash` em diferentes tamanhos de entrada
- `hash_blocks_4m`: tempo de `@blake3.hash_blocks` para gerar os hashes de todos os subblocos em cargas úteis grandes
- `merge_root`: tempo de `@blake3.merge_root` para executar a fusão em árvore de Merkle sobre um array de resumos de subblocos
