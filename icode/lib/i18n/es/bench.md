Basado en los cuatro conjuntos de datos de [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`), se comparan `icode` con la implementación oficial `moonbitlang/protobuf` y la biblioteca estándar `@json` en entornos Native (Apple M2 Max) y Wasm-GC (moonrun release):

- En comparación con `moonbitlang/protobuf`: el rendimiento geométrico medio de serialización en ambos objetivos aumenta 16,5x, el de deserialización 10,8x, y el tamaño original se reduce un 57,5 %
- En comparación con `core/json`: el rendimiento geométrico medio de serialización en ambos objetivos aumenta 23,6x, el de deserialización 28,8x, y el tamaño original se reduce un 87,6 %

![Comparación del rendimiento de serialización y deserialización de MoonBit (Native y Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Comparación del tamaño de codificación de MoonBit (icode, moonbitlang/protobuf y JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Aumento del rendimiento geométrico medio en comparación con `moonbitlang/protobuf`: serialización 31,0x, deserialización 8,9x
- Aumento del rendimiento geométrico medio en comparación con `core/json`: serialización 33,1x, deserialización 26,7x

- `log` (10 000 registros estructurados): rendimiento de serialización `icode` 2,34k ops/s / `protobuf` 56,3 ops/s / `json` 106 ops/s; rendimiento de deserialización `icode` 1,84k ops/s / `protobuf` 187 ops/s / `json` 81,9 ops/s
- `mesh` (25 000 triángulos 3D): rendimiento de serialización `icode` 749 ops/s / `protobuf` 38,8 ops/s / `json` 17,4 ops/s; rendimiento de deserialización `icode` 823 ops/s / `protobuf` 80,1 ops/s / `json` 20,0 ops/s
- `minecraft_savedata` (500 perfiles de jugador anidados): rendimiento de serialización `icode` 2,96k ops/s / `protobuf` 64,8 ops/s / `json` 97,2 ops/s; rendimiento de deserialización `icode` 1,95k ops/s / `protobuf` 189 ops/s / `json` 79,5 ops/s
- `mk48` (1000 actualizaciones de entidades): rendimiento de serialización `icode` 657 ops/s / `protobuf` 26,2 ops/s / `json` 15,8 ops/s; rendimiento de deserialización `icode` 311 ops/s / `protobuf` 51,7 ops/s / `json` 13,9 ops/s

### Wasm-GC (moonrun · release)

- Aumento del rendimiento geométrico medio en comparación con `moonbitlang/protobuf`: serialización 8,8x, deserialización 13,0x
- Aumento del rendimiento geométrico medio en comparación con `core/json`: serialización 16,8x, deserialización 31,1x

- `log` (10 000 registros estructurados): rendimiento de serialización `icode` 673 ops/s / `protobuf` 63,9 ops/s / `json` 80,5 ops/s; rendimiento de deserialización `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64,5 ops/s
- `mesh` (25 000 triángulos 3D): rendimiento de serialización `icode` 346 ops/s / `protobuf` 54,3 ops/s / `json` 11,9 ops/s; rendimiento de deserialización `icode` 551 ops/s / `protobuf` 39,9 ops/s / `json` 12,0 ops/s
- `minecraft_savedata` (500 perfiles de jugador anidados): rendimiento de serialización `icode` 900 ops/s / `protobuf` 81,2 ops/s / `json` 81,0 ops/s; rendimiento de deserialización `icode` 2,00k ops/s / `protobuf` 101 ops/s / `json` 57,5 ops/s
- `mk48` (1000 actualizaciones de entidades): rendimiento de serialización `icode` 253 ops/s / `protobuf` 31,2 ops/s / `json` 8,7 ops/s; rendimiento de deserialización `icode` 309 ops/s / `protobuf` 25,8 ops/s / `json` 7,9 ops/s

### Tamaño de codificación y resúmenes deterministas

- `log` (10 000 registros estructurados): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (ahorro del 59.4%), `json` 1.76 MiB (ahorro del 80.5%)
- `mesh` (25 000 triángulos 3D): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (ahorro del 40.0%), `json` 7.47 MiB (ahorro del 86.6%)
- `minecraft_savedata` (500 perfiles de jugadores anidados): `icode` 168.1 KiB (172086 B, fnv64 `ccb4ad8c8fd59e6a`), `protobuf` 599.2 KiB (ahorro del 72.0 %), `json` 1.64 MiB (ahorro del 90.0 %)
- `mk48` (1000 actualizaciones de entidades): `icode` 856.1 KiB (876601 B, fnv64 `379d8bf345a2631c`), `protobuf` 1.75 MiB (ahorro del 52.2 %), `json` 9.21 MiB (ahorro del 90.9 %)
