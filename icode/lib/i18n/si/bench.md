[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) මත පදනම් වූ දත්ත කට්ටල හතර (`log`, `mesh`, `minecraft_savedata`, `mk48`) භාවිතා කර, Native (Apple M2 Max) සහ Wasm-GC (moonrun release) පරිසරයන්හි, `icode` එකෙහි නිල `moonbitlang/protobuf` සහ සම්මත පුස්තකාලය `@json` හිසංසිද්ධිය:

- `moonbitlang/protobuf` සමඟ සසඳන විට: ද්වි-ලක්ෂ්‍ය සීරියලයිසේෂන් ජ්‍යාමිතික මධ්‍යන්‍ය උපයෝගිතාව 16.5x කින් වැඩි වී ඇත, ඩීසීරියලයිසේෂන් 10.8x කින් වැඩි වී ඇත, මූලික ප්‍රමාණය 57.5% කින් අඩු වී ඇත
- `core/json` සමඟ සසඳන විට: ද්වි-ලක්ෂ්‍ය සීරියලයිසේෂන් ජ්‍යාමිතික මධ්‍යන්‍ය උපයෝගිතාව 23.6x කින් වැඩි වී ඇත, ඩීසීරියලයිසේෂන් 28.8x කින් වැඩි වී ඇත, මූලික ප්‍රමාණය 87.6% කින් අඩු වී ඇත

![MoonBit සීරියලයිසේෂන් සහ ඩීසීරියලයිසේෂන් උපයෝගිතා සංසන්දනය (Native සහ Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit කේතන ප්‍රමාණ සංසන්දනය (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- `moonbitlang/protobuf` සමඟ සසඳන විට ජ්‍යාමිතික මධ්‍යන්‍ය උපයෝගිතා වැඩිවීම: සීරියලයිසේෂන් 31.0x, ඩීසීරියලයිසේෂන් 8.9x
- `core/json` සමඟ සසඳන විට ජ්‍යාමිතික මධ්‍යන්‍ය උපයෝගිතා වැඩිවීම: සීරියලයිසේෂන් 33.1x, ඩීසීරියලයිසේෂන් 26.7x

- `log` (සැලසුම්ගත ලොග් 10,000ක්): සීරියලයිසේෂන් උපයෝගිතාව `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; ඩීසීරියලයිසේෂන් උපයෝගිතාව `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (3D ත්‍රිකෝණ 25,000ක්): සීරියලයිසේෂන් උපයෝගිතාව `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; ඩීසීරියලයිසේෂන් උපයෝගිතාව `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (නෙස්ට් කළ ක්‍රීඩක ගොනු 500ක්): සීරියලයිසේෂන් උපයෝගිතාව `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; ඩීසීරියලයිසේෂන් උපයෝගිතාව `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (එන්ටි යාවත්කාලීන 1,000ක්): සීරියලයිසේෂන් උපයෝගිතාව `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; ඩීසීරියලයිසේෂන් උපයෝගිතාව `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC（moonrun · රිලීස්）

- `moonbitlang/protobuf` සමඟ සසඳන විට ජ්‍යාමිතික මධ්‍යන්‍ය උපයෝගිතා වැඩිවීම: සීරියලයිසේෂන් 8.8x, ඩීසීරියලයිසේෂන් 13.0x
- `core/json` සමඟ සසඳන විට ජ්‍යාමිතික මධ්‍යන්‍ය උපයෝගිතා වැඩිවීම: සීරියලයිසේෂන් 16.8x, ඩීසීරියලයිසේෂන් 31.1x

- `log` (සැලසුම්ගත ලොග් 10,000ක්): සීරියලයිසේෂන් උපයෝගිතාව `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; ඩීසීරියලයිසේෂන් උපයෝගිතාව `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (3D ත්‍රිකෝණ 25,000ක්): සීරියලයිසේෂන් උපයෝගිතාව `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; ඩීසීරියලයිසේෂන් උපයෝගිතාව `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (නෙස්ට් කළ ක්‍රීඩක ගොනු 500ක්): සීරියලයිසේෂන් උපයෝගිතාව `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; ඩීසීරියලයිසේෂන් උපයෝගිතාව `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (එන්ටි යාවත්කාලීන 1,000ක්): සීරියලයිසේෂන් උපයෝගිතාව `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; ඩීසීරියලයිසේෂන් උපයෝගිතාව `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### කේදන ප්‍රමාණය හා නිශ්චිත සාරාංශ

- `log`（ඉලක්කම් 10,000 ක් ව්‍යුහගත ලොග්）: `icode` 351.4 KiB（359805 B, fnv64 `4656c3b0436bcfb2`）, `protobuf` 864.9 KiB（අඩු 59.4%）, `json` 1.76 MiB（අඩු 80.5%）
- `mesh`（3D ත්‍රිකෝණ 25,000 ක්）: `icode` 1.00 MiB（1050106 B, fnv64 `cdc60e698f493558`）, `protobuf` 1.67 MiB（අඩු 40.0%）, `json` 7.47 MiB（අඩු 86.6%）
- `minecraft_savedata`（නෙස්ට් කළ ක්‍රීඩක ගොනු 500ක්）：`icode` 168.1 KiB（172086 B，fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（ඉතිරි 72.0%），`json` 1.64 MiB（ඉතිරි 90.0%）
- `mk48`（එන්ටි යාවත්කාලීන 1,000ක්）：`icode` 856.1 KiB（876601 B，fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（ඉතිරි 52.2%），`json` 9.21 MiB（ඉතිරි 90.9%）
