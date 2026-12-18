# icode/bench

Suite de pruebas de referencia de serialización de MoonBit que compara el rendimiento y el tamaño de `icode`, `moonbitlang/protobuf` y la biblioteca estándar `@json` sobre el mismo conjunto de datos.

## Conjuntos de datos de prueba

- `log`: 10.000 registros de acceso estructurados
- `mesh`: 25.000 mallas de vértices de triángulos 3D
- `minecraft_savedata`: 500 archivos de partida de jugador con anidamiento profundo
- `mk48`: 1.000 cuadros de actualización de entidades y terreno en tiempo real

## Ejecución de las pruebas

Ejecutar las pruebas de referencia en modo release tanto en Native como en Wasm-GC:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Ejecutar todas las validaciones de ida y vuelta de codificación/descodificación y las pruebas de humo `@bench`:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Análisis de rendimiento y generación de gráficos

Recopilar muestras de puntos calientes del Time Profiler de Native (`xctrace` de macOS):

```bash
moon run --release --target native --profile icode/bench
```

Exportar el código intermedio en texto de Wasm-GC (WAT) para analizar el inlining y las comprobaciones de límites:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Previsualizar localmente o subir los gráficos SVG de comparación de las tres bibliotecas y actualizar la documentación de las pruebas:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
