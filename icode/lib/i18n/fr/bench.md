Sur la base des quatre jeux de données de [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`), en Native (Apple M2 Max) et Wasm-GC (moonrun release), comparaison de `icode` avec `moonbitlang/protobuf` officiel et `@json` standard :

- Par rapport à `moonbitlang/protobuf` : le débit moyen géométrique de sérialisation sur les deux cibles augmente de 16,5x, celui de la désérialisation de 10,8x, et la taille brute diminue de 57,5 %
- Par rapport à `core/json` : le débit moyen géométrique de sérialisation sur les deux cibles augmente de 23,6x, celui de la désérialisation de 28,8x, et la taille brute diminue de 87,6 %

![Comparaison du débit de sérialisation et de désérialisation de MoonBit (Native et Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Comparaison de la taille d'encodage de MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Augmentation du débit moyen géométrique par rapport à `moonbitlang/protobuf` : sérialisation 31,0x, désérialisation 8,9x
- Augmentation du débit moyen géométrique par rapport à `core/json` : sérialisation 33,1x, désérialisation 26,7x

- `log` (10 000 journaux structurés) : débit de sérialisation `icode` 2,34 k ops/s / `protobuf` 56,3 ops/s / `json` 106 ops/s ; débit de désérialisation `icode` 1,84 k ops/s / `protobuf` 187 ops/s / `json` 81,9 ops/s
- `mesh` (25 000 triangles 3D) : débit de sérialisation `icode` 749 ops/s / `protobuf` 38,8 ops/s / `json` 17,4 ops/s ; débit de désérialisation `icode` 823 ops/s / `protobuf` 80,1 ops/s / `json` 20,0 ops/s
- `minecraft_savedata` (500 profils de joueurs imbriqués) : débit de sérialisation `icode` 2,96 k ops/s / `protobuf` 64,8 ops/s / `json` 97,2 ops/s ; débit de désérialisation `icode` 1,95 k ops/s / `protobuf` 189 ops/s / `json` 79,5 ops/s
- `mk48` (1 000 mises à jour d'entités) : débit de sérialisation `icode` 657 ops/s / `protobuf` 26,2 ops/s / `json` 15,8 ops/s ; débit de désérialisation `icode` 311 ops/s / `protobuf` 51,7 ops/s / `json` 13,9 ops/s

### Wasm-GC (moonrun · release)

- Augmentation du débit moyen géométrique par rapport à `moonbitlang/protobuf` : sérialisation 8,8x, désérialisation 13,0x
- Augmentation du débit moyen géométrique par rapport à `core/json` : sérialisation 16,8x, désérialisation 31,1x

- `log` (10 000 journaux structurés) : débit de sérialisation `icode` 673 ops/s / `protobuf` 63,9 ops/s / `json` 80,5 ops/s ; débit de désérialisation `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64,5 ops/s
- `mesh` (25 000 triangles 3D) : débit de sérialisation `icode` 346 ops/s / `protobuf` 54,3 ops/s / `json` 11,9 ops/s ; débit de désérialisation `icode` 551 ops/s / `protobuf` 39,9 ops/s / `json` 12,0 ops/s
- `minecraft_savedata` (500 profils de joueurs imbriqués) : débit de sérialisation `icode` 900 ops/s / `protobuf` 81,2 ops/s / `json` 81,0 ops/s ; débit de désérialisation `icode` 2,00 k ops/s / `protobuf` 101 ops/s / `json` 57,5 ops/s
- `mk48` (1 000 mises à jour d'entités) : débit de sérialisation `icode` 253 ops/s / `protobuf` 31,2 ops/s / `json` 8,7 ops/s ; débit de désérialisation `icode` 309 ops/s / `protobuf` 25,8 ops/s / `json` 7,9 ops/s

### Taille d'encodage et résumés déterministes

- `log` (10 000 journaux structurés) : `icode` 351,4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864,9 KiB (économie de 59,4 %), `json` 1,76 MiB (économie de 80,5 %)
- `mesh` (25 000 triangles 3D) : `icode` 1,00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1,67 MiB (économie de 40,0 %), `json` 7,47 MiB (économie de 86,6 %)
- `minecraft_savedata` (500 profils de joueurs imbriqués) : `icode` 168,1 KiB (172086 B, fnv64 `ccb4ad8c8fd59e6a`), `protobuf` 599,2 KiB (économie de 72,0 %), `json` 1,64 MiB (économie de 90,0 %)
- `mk48` (1 000 mises à jour d'entités) : `icode` 856,1 KiB (876601 B, fnv64 `379d8bf345a2631c`), `protobuf` 1,75 MiB (économie de 52,2 %), `json` 9,21 MiB (économie de 90,9 %)
