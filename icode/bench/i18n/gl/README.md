# icode/bench

Conxunto de probas de referencia de serialización de MoonBit, que compara o rendemento e o tamaño de `icode`, `moonbitlang/protobuf` e a biblioteca estándar `@json` sobre o mesmo conxunto de datos.

## Conxunto de datos de proba

- `log`: 10 000 rexistros estruturados de acceso
- `mesh`: 25 000 mallas de vértices de triángulos 3D
- `minecraft_savedata`: 500 gardados de xogador con anidamento profundo
- `mk48`: 1 000 fotogramas de actualización en tempo real de entidades e terreo

## Execución da avaliación

Executar as probas de referencia en modo release tanto en Native como en Wasm-GC:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Executar todas as comprobacións de ida e volta de codificación/descodificación e as probas de humo de `@bench`:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Análise de rendemento e xeración de gráficos

Recoller mostras dos puntos críticos do Native Time Profiler (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Exportar o código intermedio textual de Wasm-GC (WAT) para analizar as chamadas inline e as comprobacións de límites:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Previsualizar localmente ou subir o gráfico SVG comparativo das tres bibliotecas e actualizar a documentación da avaliación:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
