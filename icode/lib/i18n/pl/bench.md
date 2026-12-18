Na podstawie czterech zestawów danych z [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`), w środowiskach Native (Apple M2 Max) i Wasm-GC (moonrun release), porównano `icode` z oficjalnym `moonbitlang/protobuf` oraz standardową biblioteką `@json`:

- W stosunku do `moonbitlang/protobuf`: geometryczna średnia przepustowość serializacji dla dwóch celów docelowych wzrosła o 16,5-krotnie, deserializacji o 10,8-krotnie, a surowy rozmiar danych zmniejszył się o 57,5%
- W stosunku do `core/json`: geometryczna średnia przepustowość serializacji dla dwóch celów docelowych wzrosła o 23,6-krotnie, deserializacji o 28,8-krotnie, a surowy rozmiar danych zmniejszył się o 87,6%

![Porównanie przepustowości serializacji i deserializacji w MoonBit (Native i Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Porównanie rozmiaru kodowania w MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Wzrost geometrycznej średniej przepustowości w stosunku do `moonbitlang/protobuf`: serializacja 31,0-krotnie, deserializacja 8,9-krotnie
- Wzrost geometrycznej średniej przepustowości w stosunku do `core/json`: serializacja 33,1-krotnie, deserializacja 26,7-krotnie

- `log` (10 000 ustrukturyzowanych wpisów dziennika): przepustowość serializacji: `icode` 2,34 tys. operacji/s / `protobuf` 56,3 operacji/s / `json` 106 operacji/s; przepustowość deserializacji: `icode` 1,84 tys. operacji/s / `protobuf` 187 operacji/s / `json` 81,9 operacji/s
- `mesh` (25 000 trójkątów 3D): przepustowość serializacji: `icode` 749 operacji/s / `protobuf` 38,8 operacji/s / `json` 17,4 operacji/s; przepustowość deserializacji: `icode` 823 operacji/s / `protobuf` 80,1 operacji/s / `json` 20,0 operacji/s
- `minecraft_savedata` (500 zagnieżdżonych profili graczy): przepustowość serializacji: `icode` 2,96 tys. operacji/s / `protobuf` 64,8 operacji/s / `json` 97,2 operacji/s; przepustowość deserializacji: `icode` 1,95 tys. operacji/s / `protobuf` 189 operacji/s / `json` 79,5 operacji/s
- `mk48` (1 000 aktualizacji encji): przepustowość serializacji: `icode` 657 operacji/s / `protobuf` 26,2 operacji/s / `json` 15,8 operacji/s; przepustowość deserializacji: `icode` 311 operacji/s / `protobuf` 51,7 operacji/s / `json` 13,9 operacji/s

### Wasm-GC (moonrun · release)

- Wzrost geometrycznej średniej przepustowości w stosunku do `moonbitlang/protobuf`: serializacja 8,8-krotnie, deserializacja 13,0-krotnie
- Wzrost geometrycznej średniej przepustowości w stosunku do `core/json`: serializacja 16,8-krotnie, deserializacja 31,1-krotnie

- `log` (10 000 ustrukturyzowanych wpisów dziennika): przepustowość serializacji: `icode` 673 operacji/s / `protobuf` 63,9 operacji/s / `json` 80,5 operacji/s; przepustowość deserializacji: `icode` 962 operacji/s / `protobuf` 109 operacji/s / `json` 64,5 operacji/s
- `mesh` (25 000 trójkątów 3D): przepustowość serializacji: `icode` 346 operacji/s / `protobuf` 54,3 operacji/s / `json` 11,9 operacji/s; przepustowość deserializacji: `icode` 551 operacji/s / `protobuf` 39,9 operacji/s / `json` 12,0 operacji/s
- `minecraft_savedata` (500 zagnieżdżonych profili graczy): przepustowość serializacji: `icode` 900 operacji/s / `protobuf` 81,2 operacji/s / `json` 81,0 operacji/s; przepustowość deserializacji: `icode` 2,00 tys. operacji/s / `protobuf` 101 operacji/s / `json` 57,5 operacji/s
- `mk48` (1 000 aktualizacji encji): przepustowość serializacji: `icode` 253 operacji/s / `protobuf` 31,2 operacji/s / `json` 8,7 operacji/s; przepustowość deserializacji: `icode` 309 operacji/s / `protobuf` 25,8 operacji/s / `json` 7,9 operacji/s

### Rozmiar kodowania i deterministyczne podsumowanie

- `log` (10 000 ustrukturyzowanych wpisów dziennika): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (oszczędność 59.4%), `json` 1.76 MiB (oszczędność 80.5%)
- `mesh` (25 000 trójkątów 3D): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (oszczędność 40.0%), `json` 7.47 MiB (oszczędność 86.6%)
- `minecraft_savedata` (500 zagnieżdżonych profili graczy): `icode` 168.1 KiB (172086 B, fnv64 `ccb4ad8c8fd59e6a`), `protobuf` 599.2 KiB (oszczędność 72.0%), `json` 1.64 MiB (oszczędność 90.0%)
- `mk48` (1000 aktualizacji encji): `icode` 856.1 KiB (876601 B, fnv64 `379d8bf345a2631c`), `protobuf` 1.75 MiB (oszczędność 52.2%), `json` 9.21 MiB (oszczędność 90.9%)
