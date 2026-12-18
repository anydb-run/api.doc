Baseándose nos catro conxuntos de datos de [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata` e `mk48`), en Native (Apple M2 Max) e Wasm-GC (moonrun release), compárase `icode` co oficial `moonbitlang/protobuf` e coa biblioteca estándar `@json`:

- En comparación con `moonbitlang/protobuf`: o rendemento medio xeométrico da serialización para ambos os obxectivos aumenta 16,5x, o da deserialización aumenta 10,8x e o tamaño orixinal redúcese un 57,5%
- En comparación con `core/json`: o rendemento medio xeométrico da serialización para ambos os obxectivos aumenta 23,6x, o da deserialización aumenta 28,8x e o tamaño orixinal redúcese un 87,6%

![Comparación do rendemento de serialización e deserialización de MoonBit (Native e Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Comparación do tamaño da codificación de MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Aumento do rendemento medio xeométrico en comparación con `moonbitlang/protobuf`: serialización 31,0x, deserialización 8,9x
- Aumento do rendemento medio xeométrico en comparación con `core/json`: serialización 33,1x, deserialización 26,7x

- `log` (10 000 rexistros estruturados): rendemento de serialización `icode` 2,34k ops/s / `protobuf` 56,3 ops/s / `json` 106 ops/s; rendemento de deserialización `icode` 1,84k ops/s / `protobuf` 187 ops/s / `json` 81,9 ops/s
- `mesh` (25 000 triángulos 3D): rendemento de serialización `icode` 749 ops/s / `protobuf` 38,8 ops/s / `json` 17,4 ops/s; rendemento de deserialización `icode` 823 ops/s / `protobuf` 80,1 ops/s / `json` 20,0 ops/s
- `minecraft_savedata` (500 perfís de xogador anidados): rendemento de serialización `icode` 2,96k ops/s / `protobuf` 64,8 ops/s / `json` 97,2 ops/s; rendemento de deserialización `icode` 1,95k ops/s / `protobuf` 189 ops/s / `json` 79,5 ops/s
- `mk48` (1 000 actualizacións de entidades): rendemento de serialización `icode` 657 ops/s / `protobuf` 26,2 ops/s / `json` 15,8 ops/s; rendemento de deserialización `icode` 311 ops/s / `protobuf` 51,7 ops/s / `json` 13,9 ops/s

### Wasm-GC (moonrun · release)

- Aumento do rendemento medio xeométrico en comparación con `moonbitlang/protobuf`: serialización 8,8x, deserialización 13,0x
- Aumento do rendemento medio xeométrico en comparación con `core/json`: serialización 16,8x, deserialización 31,1x

- `log` (10 000 rexistros estruturados): rendemento de serialización `icode` 673 ops/s / `protobuf` 63,9 ops/s / `json` 80,5 ops/s; rendemento de deserialización `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64,5 ops/s
- `mesh` (25 000 triángulos 3D): rendemento de serialización `icode` 346 ops/s / `protobuf` 54,3 ops/s / `json` 11,9 ops/s; rendemento de deserialización `icode` 551 ops/s / `protobuf` 39,9 ops/s / `json` 12,0 ops/s
- `minecraft_savedata` (500 perfís de xogador anidados): rendemento de serialización `icode` 900 ops/s / `protobuf` 81,2 ops/s / `json` 81,0 ops/s; rendemento de deserialización `icode` 2,00k ops/s / `protobuf` 101 ops/s / `json` 57,5 ops/s
- `mk48` (1 000 actualizacións de entidades): rendemento de serialización `icode` 253 ops/s / `protobuf` 31,2 ops/s / `json` 8,7 ops/s; rendemento de deserialización `icode` 309 ops/s / `protobuf` 25,8 ops/s / `json` 7,9 ops/s

### Tamaño da codificación e resumo determinista

- `log` (10 000 rexistros estruturados): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (aforro do 59.4%), `json` 1.76 MiB (aforro do 80.5%)
- `mesh` (25 000 triángulos 3D): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (aforro do 40.0%), `json` 7.47 MiB (aforro do 86.6%)
- `minecraft_savedata`（500 perfís de xogador anidados）：`icode` 168.1 KiB（172086 B，fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（aforro do 72.0%），`json` 1.64 MiB（aforro do 90.0%）
- `mk48`（1 mil actualizacións de entidades）：`icode` 856.1 KiB（876601 B，fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（aforro do 52.2%），`json` 9.21 MiB（aforro do 90.9%）
