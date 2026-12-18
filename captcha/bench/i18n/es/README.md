# captcha/bench

Suite de referencia de rendimiento de extremo a extremo para la generación de CAPTCHA de clic basado en partículas de luz, el renderizado de partículas, la codificación de animaciones WebP y la verificación de clics.

La biblioteca principal se encuentra en [captcha](https://github.com/anydb-run/api/tree/main/captcha); los indicadores de comparación se detallan en la sección de evaluación de rendimiento de la documentación de la biblioteca principal.

## Modo de ejecución

Ejecutar las pruebas de referencia de extremo a extremo de Native y Wasm-GC:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Ejecutar la prueba de referencia comparativa de extremo a extremo entre MoonBit y Rust y generar los resultados:

```bash
bun ./captcha/bench/script/run.js
```

Analizar las funciones críticas mediante herramientas de muestreo y desensamblaje:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Elementos evaluados

- Generación completa del desafío: tiempo total que abarca la planificación del diseño, la interpolación de la luz ambiental, el renderizado de partículas y la codificación de animaciones WebP
- Solo renderizado de partículas: aislar y contabilizar el tiempo de composición del diseño de `targets` y de las partículas y el fondo en cada fotograma
- Solo derivación de objetivos: evaluar el tiempo de derivación de coordenadas mediante BLAKE3 y WyRand exclusivamente
- Verificación de clics: evaluar el consumo de almacenamiento y el tiempo de verificación de coincidencia con el área circular
