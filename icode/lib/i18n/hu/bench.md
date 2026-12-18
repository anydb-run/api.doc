A [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) négy adathalmazán (`log`, `mesh`, `minecraft_savedata`, `mk48`) alapulva, Native (Apple M2 Max) és Wasm-GC (moonrun release) környezetben az `icode`-t a hivatalos `moonbitlang/protobuf`-pal, valamint a standardkönyvtár `@json`-jával hasonlítjuk össze:

- A `moonbitlang/protobuf`-hoz képest: a kettős célú sorosítás geometriai átlagos áteresztőképessége 16,5-szeresre, a deszerializációé 10,8-szeresre nőtt, a nyers méret pedig 57,5%-kal csökkent
- A `core/json`-hez képest: a kettős célú sorosítás geometriai átlagos áteresztőképessége 23,6-szeresre, a deszerializációé 28,8-szeresre nőtt, a nyers méret pedig 87,6%-kal csökkent

![MoonBit sorosítási és deszerializációs áteresztőképesség-összehasonlítás (Native és Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![A MoonBit kódolási méretének összehasonlítása (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- A `moonbitlang/protobuf`-hoz képesti geometriai átlagos áteresztőképesség-növekedés: sorosítás 31,0-szeres, deszerializáció 8,9-szeres
- A `core/json`-hez képesti geometriai átlagos áteresztőképesség-növekedés: sorosítás 33,1-szeres, deszerializáció 26,7-szeres

- `log` (10 000 strukturált naplóbejegyzés): sorosítási áteresztőképesség: `icode` 2,34k művelet/s / `protobuf` 56,3 művelet/s / `json` 106 művelet/s; deszerializációs áteresztőképesség: `icode` 1,84k művelet/s / `protobuf` 187 művelet/s / `json` 81,9 művelet/s
- `mesh` (25 000 3D-s háromszög): sorosítási áteresztőképesség: `icode` 749 művelet/s / `protobuf` 38,8 művelet/s / `json` 17,4 művelet/s; deszerializációs áteresztőképesség: `icode` 823 művelet/s / `protobuf` 80,1 művelet/s / `json` 20,0 művelet/s
- `minecraft_savedata` (500 beágyazott játékosprofil): sorosítási áteresztőképesség: `icode` 2,96k művelet/s / `protobuf` 64,8 művelet/s / `json` 97,2 művelet/s; deszerializációs áteresztőképesség: `icode` 1,95k művelet/s / `protobuf` 189 művelet/s / `json` 79,5 művelet/s
- `mk48` (1 000 entitásfrissítés): sorosítási áteresztőképesség: `icode` 657 művelet/s / `protobuf` 26,2 művelet/s / `json` 15,8 művelet/s; deszerializációs áteresztőképesség: `icode` 311 művelet/s / `protobuf` 51,7 művelet/s / `json` 13,9 művelet/s

### Wasm-GC (moonrun · release)

- A `moonbitlang/protobuf`-hoz képesti geometriai átlagos áteresztőképesség-növekedés: sorosítás 8,8-szeres, deszerializáció 13,0-szeres
- A `core/json`-hez képesti geometriai átlagos áteresztőképesség-növekedés: sorosítás 16,8-szeres, deszerializáció 31,1-szeres

- `log` (10 000 strukturált naplóbejegyzés): sorosítási áteresztőképesség: `icode` 673 művelet/s / `protobuf` 63,9 művelet/s / `json` 80,5 művelet/s; deszerializációs áteresztőképesség: `icode` 962 művelet/s / `protobuf` 109 művelet/s / `json` 64,5 művelet/s
- `mesh` (25 000 3D-s háromszög): sorosítási áteresztőképesség: `icode` 346 művelet/s / `protobuf` 54,3 művelet/s / `json` 11,9 művelet/s; deszerializációs áteresztőképesség: `icode` 551 művelet/s / `protobuf` 39,9 művelet/s / `json` 12,0 művelet/s
- `minecraft_savedata` (500 beágyazott játékosprofil): sorosítási áteresztőképesség: `icode` 900 művelet/s / `protobuf` 81,2 művelet/s / `json` 81,0 művelet/s; deszerializációs áteresztőképesség: `icode` 2,00k művelet/s / `protobuf` 101 művelet/s / `json` 57,5 művelet/s
- `mk48` (1 000 entitásfrissítés): sorosítási áteresztőképesség: `icode` 253 művelet/s / `protobuf` 31,2 művelet/s / `json` 8,7 művelet/s; deszerializációs áteresztőképesség: `icode` 309 művelet/s / `protobuf` 25,8 művelet/s / `json` 7,9 művelet/s

### Kódolási méret és determinisztikus összefoglalás

- `log` (10 000 strukturált naplóbejegyzés): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (59.4% megtakarítás), `json` 1.76 MiB (80.5% megtakarítás)
- `mesh` (25 000 3D-s háromszög): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (40.0% megtakarítás), `json` 7.47 MiB (86.6% megtakarítás)
- `minecraft_savedata`（500 beágyazott játékosprofil）：`icode` 168.1 KiB（172086 B，fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（72.0% megtakarítás），`json` 1.64 MiB（90.0% megtakarítás）
- `mk48`（1 000 entitásfrissítés）：`icode` 856.1 KiB（876601 B，fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（52.2% megtakarítás），`json` 9.21 MiB（90.9% megtakarítás）
