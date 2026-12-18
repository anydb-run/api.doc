Basierend auf den vier Datensätzen aus [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`) werden `icode`, das offizielle `moonbitlang/protobuf` und die Standardbibliothek `@json` unter Native (Apple M2 Max) und Wasm-GC (moonrun release) verglichen:

- Im Vergleich zu `moonbitlang/protobuf`: Geometrische Durchschnittsdurchsatzsteigerung für Serialisierung (beide Zielplattformen) 16,5x, Deserialisierung 10,8x, Rohgröße um 57,5 % reduziert
- Im Vergleich zu `core/json`: Geometrische Durchschnittsdurchsatzsteigerung für Serialisierung (beide Zielplattformen) 23,6x, Deserialisierung 28,8x, Rohgröße um 87,6 % reduziert

![Vergleich der Serialisierungs- und Deserialisierungsdurchsätze von MoonBit (Native und Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Vergleich der Kodierungsvolumina von MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Geometrische Durchschnittsdurchsatzsteigerung im Vergleich zu `moonbitlang/protobuf`: Serialisierung 31,0x, Deserialisierung 8,9x
- Geometrische Durchschnittsdurchsatzsteigerung im Vergleich zu `core/json`: Serialisierung 33,1x, Deserialisierung 26,7x

- `log` (10.000 strukturierte Logeinträge): Serialisierungsdurchsatz `icode` 2,34k ops/s / `protobuf` 56,3 ops/s / `json` 106 ops/s; Deserialisierungsdurchsatz `icode` 1,84k ops/s / `protobuf` 187 ops/s / `json` 81,9 ops/s
- `mesh` (25.000 3D-Dreiecke): Serialisierungsdurchsatz `icode` 749 ops/s / `protobuf` 38,8 ops/s / `json` 17,4 ops/s; Deserialisierungsdurchsatz `icode` 823 ops/s / `protobuf` 80,1 ops/s / `json` 20,0 ops/s
- `minecraft_savedata` (500 verschachtelte Spielerprofile): Serialisierungsdurchsatz `icode` 2,96k ops/s / `protobuf` 64,8 ops/s / `json` 97,2 ops/s; Deserialisierungsdurchsatz `icode` 1,95k ops/s / `protobuf` 189 ops/s / `json` 79,5 ops/s
- `mk48` (1.000 Entitätsaktualisierungen): Serialisierungsdurchsatz `icode` 657 ops/s / `protobuf` 26,2 ops/s / `json` 15,8 ops/s; Deserialisierungsdurchsatz `icode` 311 ops/s / `protobuf` 51,7 ops/s / `json` 13,9 ops/s

### Wasm-GC (moonrun · release)

- Geometrische Durchschnittsdurchsatzsteigerung im Vergleich zu `moonbitlang/protobuf`: Serialisierung 8,8x, Deserialisierung 13,0x
- Geometrische Durchschnittsdurchsatzsteigerung im Vergleich zu `core/json`: Serialisierung 16,8x, Deserialisierung 31,1x

- `log` (10.000 strukturierte Logeinträge): Serialisierungsdurchsatz `icode` 673 ops/s / `protobuf` 63,9 ops/s / `json` 80,5 ops/s; Deserialisierungsdurchsatz `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64,5 ops/s
- `mesh` (25.000 3D-Dreiecke): Serialisierungsdurchsatz `icode` 346 ops/s / `protobuf` 54,3 ops/s / `json` 11,9 ops/s; Deserialisierungsdurchsatz `icode` 551 ops/s / `protobuf` 39,9 ops/s / `json` 12,0 ops/s
- `minecraft_savedata` (500 verschachtelte Spielerprofile): Serialisierungsdurchsatz `icode` 900 ops/s / `protobuf` 81,2 ops/s / `json` 81,0 ops/s; Deserialisierungsdurchsatz `icode` 2,00k ops/s / `protobuf` 101 ops/s / `json` 57,5 ops/s
- `mk48` (1.000 Entitätsaktualisierungen): Serialisierungsdurchsatz `icode` 253 ops/s / `protobuf` 31,2 ops/s / `json` 8,7 ops/s; Deserialisierungsdurchsatz `icode` 309 ops/s / `protobuf` 25,8 ops/s / `json` 7,9 ops/s

### Kodierungsvolumen und deterministische Prüfsummen

- `log` (10.000 strukturierte Protokolleinträge): `icode` 351,4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864,9 KiB (59,4 % Einsparung), `json` 1,76 MiB (80,5 % Einsparung)
- `mesh` (25.000 3D-Dreiecke): `icode` 1,00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1,67 MiB (40,0 % Einsparung), `json` 7,47 MiB (86,6 % Einsparung)
- `minecraft_savedata` (500 verschachtelte Spielerprofile): `icode` 168,1 KiB (172086 B, fnv64 `ccb4ad8c8fd59e6a`), `protobuf` 599,2 KiB (Einsparung von 72,0 %), `json` 1,64 MiB (Einsparung von 90,0 %)
- `mk48` (1.000 Entitätsaktualisierungen): `icode` 856,1 KiB (876601 B, fnv64 `379d8bf345a2631c`), `protobuf` 1,75 MiB (Einsparung von 52,2 %), `json` 9,21 MiB (Einsparung von 90,9 %)
