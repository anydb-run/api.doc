# captcha/bench

Conxunto de probas de referencia de rendemento de extremo a extremo para a xeración de captchas de partículas de luz flúida mediante selección de puntos, renderizado de partículas, codificación de animación WebP e verificación de clics.

A biblioteca principal atópase en [captcha](https://github.com/anydb-run/api/tree/main/captcha); os indicadores de comparación pódense consultar na sección de avaliación de rendemento da documentación da biblioteca principal.

## Modo de execución

Executar as probas de referencia de extremo a extremo de Native e Wasm-GC:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Executar as probas de referencia comparativas de extremo a extremo de MoonBit e Rust e xerar os resultados:

```bash
bun ./captcha/bench/script/run.js
```

Analizar as funcións críticas coas ferramentas de mostraxe e desensamblaxe:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Elementos avaliados

- Xeración completa do desafío: tempo total incluído a planificación do deseño, a interpolación da luz ambiental, o renderizado de partículas e a codificación da animación WebP
- Só renderizado de partículas: illar e contabilizar o tempo de deseño de `targets` e o de composición por fotograma das partículas e do fondo
- Só dedución de obxectivos: avaliar o tempo de derivación de coordenadas mediante BLAKE3 e WyRand
- Verificación de clics: avaliar o consumo de almacenamento e o tempo de verificación de acerto no dominio circular
