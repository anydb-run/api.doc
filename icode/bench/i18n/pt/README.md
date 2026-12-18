# icode/bench

Suite de benchmarks de serialização do MoonBit, comparando desempenho e tamanho de `icode`, `moonbitlang/protobuf` e da biblioteca padrão `@json` sob o mesmo conjunto de dados.

## Conjuntos de dados de teste

- `log`: 10 mil registros de logs de acesso estruturados
- `mesh`: 25 mil vértices de malha de triângulos 3D
- `minecraft_savedata`: 500 saves de jogador com aninhamento profundo
- `mk48`: 1 mil frames de atualização em tempo real de entidades e terreno

## Execução da avaliação

Executar benchmarks em modo release sob Native e Wasm-GC, respectivamente:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Executar todas as verificações de ida e volta de codificação/decodificação e testes de fumaça do `@bench`:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Perfis de desempenho e geração de gráficos

Coletar amostras de hotspots do Time Profiler nativo (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Exportar o código intermediário textual Wasm-GC (WAT) para análise de inline e verificação de limites:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Pré-visualizar localmente ou enviar o gráfico SVG comparativo das três bibliotecas e atualizar o documento de avaliação:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
