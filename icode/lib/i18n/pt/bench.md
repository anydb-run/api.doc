Com base nos quatro conjuntos de dados do [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`), em Native (Apple M2 Max) e Wasm-GC (moonrun release), comparando o `icode` com o `moonbitlang/protobuf` oficial e a biblioteca padrão `@json`:

- Em relação ao `moonbitlang/protobuf`: o rendimento médio geométrico de serialização para ambos os alvos aumentou 16,5x, o de desserialização aumentou 10,8x e o tamanho original reduziu 57,5%
- Em relação ao `core/json`: o rendimento médio geométrico de serialização para ambos os alvos aumentou 23,6x, o de desserialização aumentou 28,8x e o tamanho original reduziu 87,6%

![Comparação do rendimento de serialização e desserialização do MoonBit (Native e Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Comparação de tamanho de codificação do MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Aumento do rendimento médio geométrico em relação ao `moonbitlang/protobuf`: serialização 31,0x, desserialização 8,9x
- Aumento do rendimento médio geométrico em relação ao `core/json`: serialização 33,1x, desserialização 26,7x

- `log` (10 mil registros estruturados): rendimento de serialização `icode` 2,34k ops/s / `protobuf` 56,3 ops/s / `json` 106 ops/s; rendimento de desserialização `icode` 1,84k ops/s / `protobuf` 187 ops/s / `json` 81,9 ops/s
- `mesh` (25 mil triângulos 3D): rendimento de serialização `icode` 749 ops/s / `protobuf` 38,8 ops/s / `json` 17,4 ops/s; rendimento de desserialização `icode` 823 ops/s / `protobuf` 80,1 ops/s / `json` 20,0 ops/s
- `minecraft_savedata` (500 perfis de jogador aninhados): rendimento de serialização `icode` 2,96k ops/s / `protobuf` 64,8 ops/s / `json` 97,2 ops/s; rendimento de desserialização `icode` 1,95k ops/s / `protobuf` 189 ops/s / `json` 79,5 ops/s
- `mk48` (1 mil atualizações de entidades): rendimento de serialização `icode` 657 ops/s / `protobuf` 26,2 ops/s / `json` 15,8 ops/s; rendimento de desserialização `icode` 311 ops/s / `protobuf` 51,7 ops/s / `json` 13,9 ops/s

### Wasm-GC (moonrun · release)

- Aumento do rendimento médio geométrico em relação ao `moonbitlang/protobuf`: serialização 8,8x, desserialização 13,0x
- Aumento do rendimento médio geométrico em relação ao `core/json`: serialização 16,8x, desserialização 31,1x

- `log` (10 mil registros estruturados): rendimento de serialização `icode` 673 ops/s / `protobuf` 63,9 ops/s / `json` 80,5 ops/s; rendimento de desserialização `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64,5 ops/s
- `mesh` (25 mil triângulos 3D): rendimento de serialização `icode` 346 ops/s / `protobuf` 54,3 ops/s / `json` 11,9 ops/s; rendimento de desserialização `icode` 551 ops/s / `protobuf` 39,9 ops/s / `json` 12,0 ops/s
- `minecraft_savedata` (500 perfis de jogador aninhados): rendimento de serialização `icode` 900 ops/s / `protobuf` 81,2 ops/s / `json` 81,0 ops/s; rendimento de desserialização `icode` 2,00k ops/s / `protobuf` 101 ops/s / `json` 57,5 ops/s
- `mk48` (1 mil atualizações de entidades): rendimento de serialização `icode` 253 ops/s / `protobuf` 31,2 ops/s / `json` 8,7 ops/s; rendimento de desserialização `icode` 309 ops/s / `protobuf` 25,8 ops/s / `json` 7,9 ops/s

### Tamanho de codificação e resumo determinístico

- `log` (10 mil logs estruturados): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (redução de 59.4%), `json` 1.76 MiB (redução de 80.5%)
- `mesh` (25 mil triângulos 3D): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (redução de 40.0%), `json` 7.47 MiB (redução de 86.6%)
- `minecraft_savedata`（500 perfis de jogadores aninhados）：`icode` 168.1 KiB（172086 B，fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（economia de 72.0%），`json` 1.64 MiB（economia de 90.0%）
- `mk48`（1 mil atualizações de entidades）：`icode` 856.1 KiB（876601 B，fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（economia de 52.2%），`json` 9.21 MiB（economia de 90.9%）
