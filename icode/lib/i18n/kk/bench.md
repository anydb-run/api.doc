[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) негізіндегі төрт деректер жиыны (`log`, `mesh`, `minecraft_savedata`, `mk48`) бойынша Native (Apple M2 Max) және Wasm-GC (moonrun release) орталарында `icode`-ті ресми `moonbitlang/protobuf` және стандартты кітапхана `@json`-пен салыстыру:

- `moonbitlang/protobuf`-ге қарағанда: екі нысан бойынша сериализация геометриялық орташа пропусктық қуаты 16.5x-ке, десериализация 10.8x-ке өсті, бастапқы көлем 57.5%-ға азайды
- `core/json`-ге қарағанда: екі нысан бойынша сериализация геометриялық орташа пропусктық қуаты 23.6x-ке, десериализация 28.8x-ке өсті, бастапқы көлем 87.6%-ға азайды

![MoonBit сериализация мен десериализация пропусктық қуатын салыстыру (Native және Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit кодтау көлемінің салыстырмасы (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- `moonbitlang/protobuf`-ге қарағанда геометриялық орташа пропусктық қуат өсуі: сериализация 31.0x, десериализация 8.9x
- `core/json`-ге қарағанда геометриялық орташа пропусктық қуат өсуі: сериализация 33.1x, десериализация 26.7x

- `log` (10 мың құрылымдық журнал жазбасы): сериализация пропусктық қуаты `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; десериализация пропусктық қуаты `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (25 мың 3D үшбұрыш): сериализация пропусктық қуаты `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; десериализация пропусктық қуаты `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (500 қабаттасқан ойыншы профилі): сериализация пропусктық қуаты `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; десериализация пропусктық қуаты `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (1 мың нысан жаңартуы): сериализация пропусктық қуаты `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; десериализация пропусктық қуаты `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- `moonbitlang/protobuf`-ге қарағанда геометриялық орташа пропусктық қуат өсуі: сериализация 8.8x, десериализация 13.0x
- `core/json`-ге қарағанда геометриялық орташа пропусктық қуат өсуі: сериализация 16.8x, десериализация 31.1x

- `log` (10 мың құрылымдық журнал жазбасы): сериализация пропусктық қуаты `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; десериализация пропусктық қуаты `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (25 мың 3D үшбұрыш): сериализация пропусктық қуаты `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; десериализация пропусктық қуаты `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (500 қабаттасқан ойыншы профилі): сериализация пропусктық қуаты `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; десериализация пропусктық қуаты `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (1 мың нысан жаңартуы): сериализация пропусктық қуаты `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; десериализация пропусктық қуаты `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### Кодтау көлемі және детерминирленген қорытынды

- `log` (10 мың құрылымдық лог жазбасы): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (59.4% үнемделді), `json` 1.76 MiB (80.5% үнемделді)
- `mesh` (25 мың 3D үшбұрыш): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (40.0% үнемделді), `json` 7.47 MiB (86.6% үнемделді)
- `minecraft_savedata`（500 қабаттас ойыншы архивтері）：`icode` 168.1 KiB（172086 B, fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（72.0% үнемдеу），`json` 1.64 MiB（90.0% үнемдеу）
- `mk48`（1 мың объекті жаңартуы）：`icode` 856.1 KiB（876601 B, fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（52.2% үнемдеу），`json` 9.21 MiB（90.9% үнемдеу）
