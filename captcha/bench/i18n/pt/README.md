# captcha/bench

Suite de benchmark de ponta a ponta para geração de CAPTCHA por seleção de partículas de luz fluente, renderização de partículas, codificação de animação WebP e verificação por clique.

A biblioteca principal está localizada em [captcha](https://github.com/anydb-run/api/tree/main/captcha); os métricas de comparação estão na seção de avaliação de desempenho da documentação da biblioteca principal.

## Como executar

Executar os testes de benchmark de ponta a ponta em Native e Wasm-GC:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Executar o benchmark comparativo de ponta a ponta entre MoonBit e Rust e gerar os resultados:

```bash
bun ./captcha/bench/script/run.js
```

Analisar funções críticas com ferramentas de amostragem e desmontagem:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Itens avaliados

- Geração completa do desafio: tempo total que abrange planejamento do layout, interpolação de luz ambiente, renderização de partículas e codificação de animação WebP
- Apenas renderização de partículas: estatísticas isoladas do layout `targets` e do tempo de composição de partículas e fundo por quadro
- Apenas derivação de alvos: avaliar o tempo de derivação de coordenadas usando apenas BLAKE3 e WyRand
- Verificação de clique: avaliar o consumo de armazenamento e o tempo de verificação de acerto em região circular
