[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) долбоорунун төрт маалымат топтомунун (`log`, `mesh`, `minecraft_savedata`, `mk48`) негизинде, Native (Apple M2 Max) жана Wasm-GC (moonrun release) шарттарында `icode` расмий `moonbitlang/protobuf` жана стандарттык китепкана `@json` менен салыштырылды:

- `moonbitlang/protobuf` менен салыштырганда: эки максаттагы сериалдаштыруунун геометриялык орточо өндүрүмдүүлүгү 16.5 эсе, десериалдаштыруу 10.8 эсе жогорулап, баштапкы көлөм 57.5% кичирейди
- `core/json` менен салыштырганда: эки максаттагы сериалдаштыруунун геометриялык орточо өндүрүмдүүлүгү 23.6 эсе, десериалдаштыруу 28.8 эсе жогорулап, баштапкы көлөм 87.6% кичирейди

![MoonBit сериалдаштыруу жана десериалдаштыруу өндүрүмдүүлүгүнүн салыштырылышы (Native жана Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit'тин коддоо көлөмүнүн салыштырылышы (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- `moonbitlang/protobuf` менен салыштырганда геометриялык орточо өндүрүмдүүлүктүн өсүшү: сериалдаштыруу 31.0 эсе, десериалдаштыруу 8.9 эсе
- `core/json` менен салыштырганда геометриялык орточо өндүрүмдүүлүктүн өсүшү: сериалдаштыруу 33.1 эсе, десериалдаштыруу 26.7 эсе

- `log` (10 миң түзүмдүү лог жазуусу): сериалдаштыруу өндүрүмдүүлүгү `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; десериалдаштыруу өндүрүмдүүлүгү `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (25 миң 3D үч бурчтук): сериалдаштыруу өндүрүмдүүлүгү `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; десериалдаштыруу өндүрүмдүүлүгү `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (500 кабатташкан оюнчу профили): сериалдаштыруу өндүрүмдүүлүгү `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; десериалдаштыруу өндүрүмдүүлүгү `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (1 миң объект жаңылоосу): сериалдаштыруу өндүрүмдүүлүгү `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; десериалдаштыруу өндүрүмдүүлүгү `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- `moonbitlang/protobuf` менен салыштырганда геометриялык орточо өндүрүмдүүлүктүн өсүшү: сериалдаштыруу 8.8 эсе, десериалдаштыруу 13.0 эсе
- `core/json` менен салыштырганда геометриялык орточо өндүрүмдүүлүктүн өсүшү: сериалдаштыруу 16.8 эсе, десериалдаштыруу 31.1 эсе

- `log` (10 миң түзүмдүү лог жазуусу): сериалдаштыруу өндүрүмдүүлүгү `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; десериалдаштыруу өндүрүмдүүлүгү `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (25 миң 3D үч бурчтук): сериалдаштыруу өндүрүмдүүлүгү `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; десериалдаштыруу өндүрүмдүүлүгү `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (500 кабатташкан оюнчу профили): сериалдаштыруу өндүрүмдүүлүгү `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; десериалдаштыруу өндүрүмдүүлүгү `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (1 миң объект жаңылоосу): сериалдаштыруу өндүрүмдүүлүгү `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; десериалдаштыруу өндүрүмдүүлүгү `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### Коддоо көлөмү жана детерминисттик кыскача маалымат

- `log` (10 миң структуралуу лог): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (59.4% үнөм), `json` 1.76 MiB (80.5% үнөм)
- `mesh` (25 миң 3D үч бурчтук): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (40.0% үнөм), `json` 7.47 MiB (86.6% үнөм)
- `minecraft_savedata`（500 кабатталган оюнчу профили）：`icode` 168.1 KiB（172086 B，fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（72.0% үнөмдөлөт），`json` 1.64 MiB（90.0% үнөмдөлөт）
- `mk48`（1 миң объекттин жаңыртылышы）：`icode` 856.1 KiB（876601 B，fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（52.2% үнөмдөлөт），`json` 9.21 MiB（90.9% үнөмдөлөт）
