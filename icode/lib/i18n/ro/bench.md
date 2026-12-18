Pe baza celor patru seturi de date din [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`), pe Native (Apple M2 Max) și Wasm-GC (moonrun release), comparăm `icode` cu `moonbitlang/protobuf` oficial și cu `@json` din biblioteca standard:

- Față de `moonbitlang/protobuf`: randamentul mediu geometric al serializării pentru ambele ținte a crescut de 16,5x, cel al deserializării de 10,8x, iar dimensiunea brută a scăzut cu 57,5%
- Față de `core/json`: randamentul mediu geometric al serializării pentru ambele ținte a crescut de 23,6x, cel al deserializării de 28,8x, iar dimensiunea brută a scăzut cu 87,6%

![Comparația randamentului de serializare și deserializare MoonBit (Native și Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Comparația dimensiunii codificate MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Creșterea randamentului mediu geometric față de `moonbitlang/protobuf`: serializare 31,0x, deserializare 8,9x
- Creșterea randamentului mediu geometric față de `core/json`: serializare 33,1x, deserializare 26,7x

- `log` (10.000 de intrări de jurnal structurate): randament de serializare `icode` 2,34k ops/s / `protobuf` 56,3 ops/s / `json` 106 ops/s; randament de deserializare `icode` 1,84k ops/s / `protobuf` 187 ops/s / `json` 81,9 ops/s
- `mesh` (25.000 de triunghiuri 3D): randament de serializare `icode` 749 ops/s / `protobuf` 38,8 ops/s / `json` 17,4 ops/s; randament de deserializare `icode` 823 ops/s / `protobuf` 80,1 ops/s / `json` 20,0 ops/s
- `minecraft_savedata` (500 de profiluri de jucător imbricate): randament de serializare `icode` 2,96k ops/s / `protobuf` 64,8 ops/s / `json` 97,2 ops/s; randament de deserializare `icode` 1,95k ops/s / `protobuf` 189 ops/s / `json` 79,5 ops/s
- `mk48` (1.000 de actualizări de entități): randament de serializare `icode` 657 ops/s / `protobuf` 26,2 ops/s / `json` 15,8 ops/s; randament de deserializare `icode` 311 ops/s / `protobuf` 51,7 ops/s / `json` 13,9 ops/s

### Wasm-GC (moonrun · release)

- Creșterea randamentului mediu geometric față de `moonbitlang/protobuf`: serializare 8,8x, deserializare 13,0x
- Creșterea randamentului mediu geometric față de `core/json`: serializare 16,8x, deserializare 31,1x

- `log` (10.000 de intrări de jurnal structurate): randament de serializare `icode` 673 ops/s / `protobuf` 63,9 ops/s / `json` 80,5 ops/s; randament de deserializare `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64,5 ops/s
- `mesh` (25.000 de triunghiuri 3D): randament de serializare `icode` 346 ops/s / `protobuf` 54,3 ops/s / `json` 11,9 ops/s; randament de deserializare `icode` 551 ops/s / `protobuf` 39,9 ops/s / `json` 12,0 ops/s
- `minecraft_savedata` (500 de profiluri de jucător imbricate): randament de serializare `icode` 900 ops/s / `protobuf` 81,2 ops/s / `json` 81,0 ops/s; randament de deserializare `icode` 2,00k ops/s / `protobuf` 101 ops/s / `json` 57,5 ops/s
- `mk48` (1.000 de actualizări de entități): randament de serializare `icode` 253 ops/s / `protobuf` 31,2 ops/s / `json` 8,7 ops/s; randament de deserializare `icode` 309 ops/s / `protobuf` 25,8 ops/s / `json` 7,9 ops/s

### Dimensiunea codificată și rezumatul determinist

- `log` (10.000 de înregistrări de jurnal structurate): `icode` 351,4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864,9 KiB (economisire de 59,4%), `json` 1,76 MiB (economisire de 80,5%)
- `mesh` (25.000 de triunghiuri 3D): `icode` 1,00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1,67 MiB (economisire de 40,0%), `json` 7,47 MiB (economisire de 86,6%)
- `minecraft_savedata` (500 de profiluri de jucători imbricate): `icode` 168,1 KiB (172086 B, fnv64 `ccb4ad8c8fd59e6a`), `protobuf` 599,2 KiB (economisire de 72,0%), `json` 1,64 MiB (economisire de 90,0%)
- `mk48` (1000 de actualizări de entități): `icode` 856,1 KiB (876601 B, fnv64 `379d8bf345a2631c`), `protobuf` 1,75 MiB (economisire de 52,2%), `json` 9,21 MiB (economisire de 90,9%)
