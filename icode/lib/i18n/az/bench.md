[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) əsasındakı dörd məlumat dəsti (`log`, `mesh`, `minecraft_savedata`, `mk48`) ilə Native (Apple M2 Max) və Wasm-GC (moonrun release) mühitlərində `icode`-nin rəsmi `moonbitlang/protobuf` və standart kitabxana `@json` ilə müqayisəsi:

- `moonbitlang/protobuf` ilə müqayisədə: iki hədəf üçün serializasiyanın həndəsi orta məhsuldarlığı 16.5x, deserializasiya 10.8x artmışdır, ilkin həcm 57.5% azalmışdır
- `core/json` ilə müqayisədə: iki hədəf üçün serializasiyanın həndəsi orta məhsuldarlığı 23.6x, deserializasiya 28.8x artmışdır, ilkin həcm 87.6% azalmışdır

![MoonBit-in serializasiya və deserializasiya məhsuldarlıqlarının müqayisəsi (Native və Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit-in kodlaşdırma həcmi müqayisəsi (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- `moonbitlang/protobuf` ilə müqayisədə həndəsi orta məhsuldarlıq artımı: serializasiya 31.0x, deserializasiya 8.9x
- `core/json` ilə müqayisədə həndəsi orta məhsuldarlıq artımı: serializasiya 33.1x, deserializasiya 26.7x

- `log` (10 min strukturlu jurnal qeydi): serializasiya məhsuldarlığı — `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; deserializasiya məhsuldarlığı — `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (25 min 3D üçbucaq): serializasiya məhsuldarlığı — `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; deserializasiya məhsuldarlığı — `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (500 qoşu oyunçu profili): serializasiya məhsuldarlığı — `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; deserializasiya məhsuldarlığı — `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (1 min obyekt yeniləməsi): serializasiya məhsuldarlığı — `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; deserializasiya məhsuldarlığı — `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- `moonbitlang/protobuf` ilə müqayisədə həndəsi orta məhsuldarlıq artımı: serializasiya 8.8x, deserializasiya 13.0x
- `core/json` ilə müqayisədə həndəsi orta məhsuldarlıq artımı: serializasiya 16.8x, deserializasiya 31.1x

- `log` (10 min strukturlu jurnal qeydi): serializasiya məhsuldarlığı — `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; deserializasiya məhsuldarlığı — `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (25 min 3D üçbucaq): serializasiya məhsuldarlığı — `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; deserializasiya məhsuldarlığı — `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (500 qoşu oyunçu profili): serializasiya məhsuldarlığı — `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; deserializasiya məhsuldarlığı — `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (1 min obyekt yeniləməsi): serializasiya məhsuldarlığı — `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; deserializasiya məhsuldarlığı — `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### Kodlaşdırma həcmi və deterministik xülasə

- `log` (10 min strukturlaşdırılmış jurnal qeydi): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (59.4% qənaət), `json` 1.76 MiB (80.5% qənaət)
- `mesh` (25 min 3D üçbucaq): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (40.0% qənaət), `json` 7.47 MiB (86.6% qənaət)
- `minecraft_savedata` (500 iç-içə oyunçu profili): `icode` 168.1 KiB (172086 B, fnv64 `ccb4ad8c8fd59e6a`), `protobuf` 599.2 KiB (72,0% qənaət), `json` 1.64 MiB (90,0% qənaət)
- `mk48` (1 min obyekt yeniləməsi): `icode` 856.1 KiB (876601 B, fnv64 `379d8bf345a2631c`), `protobuf` 1.75 MiB (52,2% qənaət), `json` 9.21 MiB (90,9% qənaət)
