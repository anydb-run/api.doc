[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) asosidagi to‘rtta ma’lumotlar to‘plami (`log`, `mesh`, `minecraft_savedata`, `mk48`) uchun Native (Apple M2 Max) va Wasm-GC (moonrun release) muhitlarida `icode` ni rasmiy `moonbitlang/protobuf` hamda standart kutubxona `@json` bilan taqqoslash:

- `moonbitlang/protobuf` ga nisbatan: ikki maqsad uchun seriyallashning geometrik o'rtacha o'tkazish qobiliyati 16.5x ga oshgan, deserializatsiya 10.8x ga oshgan, asl hajm 57.5% ga kamaygan
- `core/json` ga nisbatan: ikki maqsad uchun seriyallashning geometrik o'rtacha o'tkazish qobiliyati 23.6x ga oshgan, deserializatsiya 28.8x ga oshgan, asl hajm 87.6% ga kamaygan

![MoonBit seriyallash va deserializatsiya o'tkazish qobiliyati taqqoslashi (Native va Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit kodlash hajmi taqqoslash (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- `moonbitlang/protobuf` ga nisbatan geometrik o'rtacha o'tkazish qobiliyati o'sishi: seriyallash 31.0x, deserializatsiya 8.9x
- `core/json` ga nisbatan geometrik o'rtacha o'tkazish qobiliyati o'sishi: seriyallash 33.1x, deserializatsiya 26.7x

- `log` (10 mingta strukturallashgan jurnal yozuvi): seriyallash o'tkazish qobiliyati `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; deserializatsiya o'tkazish qobiliyati `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (25 mingta 3D uchburchak): seriyallash o'tkazish qobiliyati `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; deserializatsiya o'tkazish qobiliyati `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (500 ta ichma-ich joylashgan o'yinchi profili): seriyallash o'tkazish qobiliyati `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; deserializatsiya o'tkazish qobiliyati `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (1 mingta obyekt yangilanishi): seriyallash o'tkazish qobiliyati `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; deserializatsiya o'tkazish qobiliyati `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- `moonbitlang/protobuf` ga nisbatan geometrik o'rtacha o'tkazish qobiliyati o'sishi: seriyallash 8.8x, deserializatsiya 13.0x
- `core/json` ga nisbatan geometrik o'rtacha o'tkazish qobiliyati o'sishi: seriyallash 16.8x, deserializatsiya 31.1x

- `log` (10 mingta strukturallashgan jurnal yozuvi): seriyallash o'tkazish qobiliyati `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; deserializatsiya o'tkazish qobiliyati `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (25 mingta 3D uchburchak): seriyallash o'tkazish qobiliyati `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; deserializatsiya o'tkazish qobiliyati `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (500 ta ichma-ich joylashgan o'yinchi profili): seriyallash o'tkazish qobiliyati `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; deserializatsiya o'tkazish qobiliyati `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (1 mingta obyekt yangilanishi): seriyallash o'tkazish qobiliyati `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; deserializatsiya o'tkazish qobiliyati `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### Kodlash hajmi va deterministik xulosalar

- `log` (10 ming tuzilgan log yozuvi): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (59.4% tejaldi), `json` 1.76 MiB (80.5% tejaldi)
- `mesh` (25 ming 3D uchburchak): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (40.0% tejaldi), `json` 7.47 MiB (86.6% tejaldi)
- `minecraft_savedata` (500 ta ichma-ich joylashgan o'yinchi profili): `icode` 168.1 KiB (172086 B, fnv64 `ccb4ad8c8fd59e6a`), `protobuf` 599.2 KiB (72.0% tejaldi), `json` 1.64 MiB (90.0% tejaldi)
- `mk48` (1 ming entitet yangilanishi): `icode` 856.1 KiB (876601 B, fnv64 `379d8bf345a2631c`), `protobuf` 1.75 MiB (52.2% tejaldi), `json` 9.21 MiB (90.9% tejaldi)
