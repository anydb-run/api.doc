# color/bench

Kit de benchmark de desempenho para conversão entre espaços de cor RGB/RGBA e YUV420, que mede a taxa de transferência de codificação e decodificação do [color](https://github.com/anydb-run/api/tree/main/color) e a compara com a implementação de referência nativa em C `libwebp`.

## Como executar

Execute o benchmark do MoonBit em modo Native ou Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Compile e execute o programa de referência em C `libwebp` e realize o benchmark comparativo do MoonBit:

```bash
bun ./color/bench/script/run.js
```

Visualize ou gere o gráfico SVG comparativo e execute a análise de desempenho:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Itens avaliados

- `rgb_to_yuv_512`: codificação de RGB24 para o plano YUV420 em resolução média (512×384)
- `rgba_to_yuv_1080p`: codificação de RGBA32 para o plano YUV420 em Full HD (1920×1080)
- `yuv_to_rgb_512`: reconversão de YUV420 para RGB24 em resolução média (512×384)
- `yuv_to_rgba_1080p`: reconversão de YUV420 para RGBA32 em Full HD (1920×1080)
