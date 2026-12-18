Basandosi sui quattro set di dati di [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`), confrontiamo `icode` con l'implementazione ufficiale `moonbitlang/protobuf` e la libreria standard `@json` su Native (Apple M2 Max) e Wasm-GC (moonrun release):

- Rispetto a `moonbitlang/protobuf`: throughput medio geometrico di serializzazione su entrambi i target in aumento del 16,5x, deserializzazione del 10,8x, volume originale ridotto del 57,5%
- Rispetto a `core/json`: throughput medio geometrico di serializzazione su entrambi i target in aumento del 23,6x, deserializzazione del 28,8x, volume originale ridotto dell'87,6%

![Confronto del throughput di serializzazione e deserializzazione di MoonBit (Native e Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Confronto delle dimensioni di codifica di MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Aumento del throughput medio geometrico rispetto a `moonbitlang/protobuf`: serializzazione 31,0x, deserializzazione 8,9x
- Aumento del throughput medio geometrico rispetto a `core/json`: serializzazione 33,1x, deserializzazione 26,7x

- `log` (10.000 log strutturati): throughput di serializzazione `icode` 2,34k ops/s / `protobuf` 56,3 ops/s / `json` 106 ops/s; throughput di deserializzazione `icode` 1,84k ops/s / `protobuf` 187 ops/s / `json` 81,9 ops/s
- `mesh` (25.000 triangoli 3D): throughput di serializzazione `icode` 749 ops/s / `protobuf` 38,8 ops/s / `json` 17,4 ops/s; throughput di deserializzazione `icode` 823 ops/s / `protobuf` 80,1 ops/s / `json` 20,0 ops/s
- `minecraft_savedata` (500 profili di giocatore annidati): throughput di serializzazione `icode` 2,96k ops/s / `protobuf` 64,8 ops/s / `json` 97,2 ops/s; throughput di deserializzazione `icode` 1,95k ops/s / `protobuf` 189 ops/s / `json` 79,5 ops/s
- `mk48` (1.000 aggiornamenti di entità): throughput di serializzazione `icode` 657 ops/s / `protobuf` 26,2 ops/s / `json` 15,8 ops/s; throughput di deserializzazione `icode` 311 ops/s / `protobuf` 51,7 ops/s / `json` 13,9 ops/s

### Wasm-GC (moonrun · release)

- Aumento del throughput medio geometrico rispetto a `moonbitlang/protobuf`: serializzazione 8,8x, deserializzazione 13,0x
- Aumento del throughput medio geometrico rispetto a `core/json`: serializzazione 16,8x, deserializzazione 31,1x

- `log` (10.000 log strutturati): throughput di serializzazione `icode` 673 ops/s / `protobuf` 63,9 ops/s / `json` 80,5 ops/s; throughput di deserializzazione `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64,5 ops/s
- `mesh` (25.000 triangoli 3D): throughput di serializzazione `icode` 346 ops/s / `protobuf` 54,3 ops/s / `json` 11,9 ops/s; throughput di deserializzazione `icode` 551 ops/s / `protobuf` 39,9 ops/s / `json` 12,0 ops/s
- `minecraft_savedata` (500 profili di giocatore annidati): throughput di serializzazione `icode` 900 ops/s / `protobuf` 81,2 ops/s / `json` 81,0 ops/s; throughput di deserializzazione `icode` 2,00k ops/s / `protobuf` 101 ops/s / `json` 57,5 ops/s
- `mk48` (1.000 aggiornamenti di entità): throughput di serializzazione `icode` 253 ops/s / `protobuf` 31,2 ops/s / `json` 8,7 ops/s; throughput di deserializzazione `icode` 309 ops/s / `protobuf` 25,8 ops/s / `json` 7,9 ops/s

### Dimensioni di codifica e riepilogo deterministico

- `log` (10.000 log strutturati): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (risparmio 59.4%), `json` 1.76 MiB (risparmio 80.5%)
- `mesh` (25.000 triangoli 3D): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (risparmio 40.0%), `json` 7.47 MiB (risparmio 86.6%)
- `minecraft_savedata`（500 profili di giocatore annidati）：`icode` 168.1 KiB（172086 B, fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（risparmio del 72.0%），`json` 1.64 MiB（risparmio del 90.0%）
- `mk48`（1000 aggiornamenti di entità）：`icode` 856.1 KiB（876601 B, fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（risparmio del 52.2%），`json` 9.21 MiB（risparmio del 90.9%）
