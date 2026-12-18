На аснове чатырох набораў даных з [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`), у Native (Apple M2 Max) і Wasm-GC (moonrun release) параўнанне `icode` з афіцыйным `moonbitlang/protobuf` і стандартнай бібліятэкай `@json`:

- Адносна `moonbitlang/protobuf`: геаметрычнае сярэдняе павышэнне прадукцыйнасці серыялізацыі для двух мэтаў — у 16,5 раза, дэсерыялізацыі — у 10,8 раза; зыходны аб'ём скараціўся на 57,5%
- Адносна `core/json`: геаметрычнае сярэдняе павышэнне прадукцыйнасці серыялізацыі для двух мэтаў — у 23,6 раза, дэсерыялізацыі — у 28,8 раза; зыходны аб'ём скараціўся на 87,6%

![Параўнанне прадукцыйнасці серыялізацыі і дэсерыялізацыі ў MoonBit (Native і Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Параўнанне аб'ёму кадавання MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Адносна `moonbitlang/protobuf` геаметрычнае сярэдняе павышэнне прадукцыйнасці: серыялізацыя — у 31,0 раза, дэсерыялізацыя — у 8,9 раза
- Адносна `core/json` геаметрычнае сярэдняе павышэнне прадукцыйнасці: серыялізацыя — у 33,1 раза, дэсерыялізацыя — у 26,7 раза

- `log` (10 тыс. структураваных запісаў лага): прадукцыйнасць серыялізацыі — `icode` 2,34k ops/s / `protobuf` 56,3 ops/s / `json` 106 ops/s; прадукцыйнасць дэсерыялізацыі — `icode` 1,84k ops/s / `protobuf` 187 ops/s / `json` 81,9 ops/s
- `mesh` (25 тыс. 3D-трохвугольнікаў): прадукцыйнасць серыялізацыі — `icode` 749 ops/s / `protobuf` 38,8 ops/s / `json` 17,4 ops/s; прадукцыйнасць дэсерыялізацыі — `icode` 823 ops/s / `protobuf` 80,1 ops/s / `json` 20,0 ops/s
- `minecraft_savedata` (500 укладзеных профіляў гульцоў): прадукцыйнасць серыялізацыі — `icode` 2,96k ops/s / `protobuf` 64,8 ops/s / `json` 97,2 ops/s; прадукцыйнасць дэсерыялізацыі — `icode` 1,95k ops/s / `protobuf` 189 ops/s / `json` 79,5 ops/s
- `mk48` (1 тыс. абнаўленняў сутнасцей): прадукцыйнасць серыялізацыі — `icode` 657 ops/s / `protobuf` 26,2 ops/s / `json` 15,8 ops/s; прадукцыйнасць дэсерыялізацыі — `icode` 311 ops/s / `protobuf` 51,7 ops/s / `json` 13,9 ops/s

### Wasm-GC (moonrun · release)

- Адносна `moonbitlang/protobuf` геаметрычнае сярэдняе павышэнне прадукцыйнасці: серыялізацыя — у 8,8 раза, дэсерыялізацыя — у 13,0 раза
- Адносна `core/json` геаметрычнае сярэдняе павышэнне прадукцыйнасці: серыялізацыя — у 16,8 раза, дэсерыялізацыя — у 31,1 раза

- `log` (10 тыс. структураваных запісаў лага): прадукцыйнасць серыялізацыі — `icode` 673 ops/s / `protobuf` 63,9 ops/s / `json` 80,5 ops/s; прадукцыйнасць дэсерыялізацыі — `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64,5 ops/s
- `mesh` (25 тыс. 3D-трохвугольнікаў): прадукцыйнасць серыялізацыі — `icode` 346 ops/s / `protobuf` 54,3 ops/s / `json` 11,9 ops/s; прадукцыйнасць дэсерыялізацыі — `icode` 551 ops/s / `protobuf` 39,9 ops/s / `json` 12,0 ops/s
- `minecraft_savedata` (500 укладзеных профіляў гульцоў): прадукцыйнасць серыялізацыі — `icode` 900 ops/s / `protobuf` 81,2 ops/s / `json` 81,0 ops/s; прадукцыйнасць дэсерыялізацыі — `icode` 2,00k ops/s / `protobuf` 101 ops/s / `json` 57,5 ops/s
- `mk48` (1 тыс. абнаўленняў сутнасцей): прадукцыйнасць серыялізацыі — `icode` 253 ops/s / `protobuf` 31,2 ops/s / `json` 8,7 ops/s; прадукцыйнасць дэсерыялізацыі — `icode` 309 ops/s / `protobuf` 25,8 ops/s / `json` 7,9 ops/s

### Аб'ём кадавання і дэтэрмінаваны зводны вынік

- `log` (10 тыс. структураваных запісаў лага): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (эканомія 59.4%), `json` 1.76 MiB (эканомія 80.5%)
- `mesh` (25 тыс. 3D-трохвугольнікаў): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (эканомія 40.0%), `json` 7.47 MiB (эканомія 86.6%)
- `minecraft_savedata`（500 узаных профіляў гульцоў）：`icode` 168.1 KiB（172086 B，fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（эканомія 72.0%），`json` 1.64 MiB（эканомія 90.0%）
- `mk48`（1 тысяча абнаўленняў сутнасцей）：`icode` 856.1 KiB（876601 B，fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（эканомія 52.2%），`json` 9.21 MiB（эканомія 90.9%）
