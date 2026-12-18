[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark)-ലെ നാല് ഡാറ്റാസെറ്റുകൾ (`log`, `mesh`, `minecraft_savedata`, `mk48`) ഉപയോഗിച്ച്, Native (Apple M2 Max) എന്നതിലും Wasm-GC (moonrun release) എന്നതിലും `icode`-നെ ഔദ്യോഗിക `moonbitlang/protobuf`-ഉം സ്റ്റാൻഡേർഡ് ലൈബ്രറിയുടെ `@json`-ഉം എന്നിവയുമായി താരതമ്യം ചെയ്യുന്നു:

- `moonbitlang/protobuf`-നെ അപേക്ഷിച്ച്: ഡ്യുവൽ-ടാർഗെറ്റ് സീരിയലൈസേഷൻ ജ്യാമിതീയ ശരാശരി ത്രൂട്ട്പുട്ട് 16.5x വർദ്ധിച്ചു, ഡീസീരിയലൈസേഷൻ 10.8x വർദ്ധിച്ചു, മൂല വലുപ്പം 57.5% കുറഞ്ഞു
- `core/json`-നെ അപേക്ഷിച്ച്: ഡ്യുവൽ-ടാർഗെറ്റ് സീരിയലൈസേഷൻ ജ്യാമിതീയ ശരാശരി ത്രൂട്ട്പുട്ട് 23.6x വർദ്ധിച്ചു, ഡീസീരിയലൈസേഷൻ 28.8x വർദ്ധിച്ചു, മൂല വലുപ്പം 87.6% കുറഞ്ഞു

![MoonBit സീരിയലൈസേഷനെയും ഡീസീരിയലൈസേഷനെയും ത്രൂട്ട്പുട്ട് താരതമ്യം (Native-ഉം Wasm-GC-ഉം)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit എൻകോഡിങ് വലുപ്പം താരതമ്യം (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- `moonbitlang/protobuf`-നെ അപേക്ഷിച്ച് ജ്യാമിതീയ ശരാശരി ത്രൂട്ട്പുട്ട് വർധന: സീരിയലൈസേഷൻ 31.0x, ഡീസീരിയലൈസേഷൻ 8.9x
- `core/json`-നെ അപേക്ഷിച്ച് ജ്യാമിതീയ ശരാശരി ത്രൂട്ട്പുട്ട് വർധന: സീരിയലൈസേഷൻ 33.1x, ഡീസീരിയലൈസേഷൻ 26.7x

- `log` (10,000 ഘടനാപരമായ ലോഗുകൾ): സീരിയലൈസേഷൻ ത്രൂട്ട്പുട്ട് `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; ഡീസീരിയലൈസേഷൻ ത്രൂട്ട്പുട്ട് `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (25,000 3D ത്രികോണങ്ങൾ): സീരിയലൈസേഷൻ ത്രൂട്ട്പുട്ട് `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; ഡീസീരിയലൈസേഷൻ ത്രൂട്ട്പുട്ട് `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (500 നെസ്റ്റഡ് പ്ലെയേർ പ്രൊഫൈലുകൾ): സീരിയലൈസേഷൻ ത്രൂട്ട്പുട്ട് `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; ഡീസീരിയലൈസേഷൻ ത്രൂട്ട്പുട്ട് `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (1,000 എൻടിറ്റി അപ്ഡേറ്റുകൾ): സീരിയലൈസേഷൻ ത്രൂട്ട്പുട്ട് `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; ഡീസീരിയലൈസേഷൻ ത്രൂട്ട്പുട്ട് `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- `moonbitlang/protobuf`-നെ അപേക്ഷിച്ച് ജ്യാമിതീയ ശരാശരി ത്രൂട്ട്പുട്ട് വർധന: സീരിയലൈസേഷൻ 8.8x, ഡീസീരിയലൈസേഷൻ 13.0x
- `core/json`-നെ അപേക്ഷിച്ച് ജ്യാമിതീയ ശരാശരി ത്രൂട്ട്പുട്ട് വർധന: സീരിയലൈസേഷൻ 16.8x, ഡീസീരിയലൈസേഷൻ 31.1x

- `log` (10,000 ഘടനാപരമായ ലോഗുകൾ): സീരിയലൈസേഷൻ ത്രൂട്ട്പുട്ട് `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; ഡീസീരിയലൈസേഷൻ ത്രൂട്ട്പുട്ട് `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (25,000 3D ത്രികോണങ്ങൾ): സീരിയലൈസേഷൻ ത്രൂട്ട്പുട്ട് `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; ഡീസീരിയലൈസേഷൻ ത്രൂട്ട്പുട്ട് `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (500 നെസ്റ്റഡ് പ്ലെയേർ പ്രൊഫൈലുകൾ): സീരിയലൈസേഷൻ ത്രൂട്ട്പുട്ട് `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; ഡീസീരിയലൈസേഷൻ ത്രൂട്ട്പുട്ട് `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (1,000 എൻടിറ്റി അപ്ഡേറ്റുകൾ): സീരിയലൈസേഷൻ ത്രൂട്ട്പുട്ട് `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; ഡീസീരിയലൈസേഷൻ ത്രൂട്ട്പുട്ട് `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### എൻകോഡിങ് വലുപ്പവും നിശ്ചിത സാരാംശവും

- `log` (10,000 ഘടനാപരമായ ലോഗുകൾ): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (59.4% സംരക്ഷണം), `json` 1.76 MiB (80.5% സംരക്ഷണം)
- `mesh` (25,000 3D ത്രികോണങ്ങൾ): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (40.0% സംരക്ഷണം), `json` 7.47 MiB (86.6% സംരക്ഷണം)
- `minecraft_savedata`（500 നെസ്റ്റഡ് പ്ലേയർ പ്രൊഫൈലുകൾ）：`icode` 168.1 KiB（172086 B，fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（72.0% ലാഭിക്കൽ），`json` 1.64 MiB（90.0% ലാഭിക്കൽ）
- `mk48`（1000 എന്റിറ്റി അപ്ഡേറ്റുകൾ）：`icode` 856.1 KiB（876601 B，fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（52.2% ലാഭിക്കൽ），`json` 9.21 MiB（90.9% ലാഭിക്കൽ）
