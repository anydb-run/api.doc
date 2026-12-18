[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) ਦੇ ਚਾਰ ਡੇਟਾਸੈੱਟਾਂ (`log`, `mesh`, `minecraft_savedata`, `mk48`) ਦੇ ਆਧਾਰ 'ਤੇ, Native (Apple M2 Max) ਅਤੇ Wasm-GC (moonrun release) 'ਤੇ, `icode` ਦੀ ਤੁਲਨਾ ਅਧਿਕਾਰਤ `moonbitlang/protobuf` ਅਤੇ ਮਿਆਰੀ ਲਾਇਬ੍ਰੇਰੀ `@json` ਨਾਲ:

- `moonbitlang/protobuf` ਦੇ ਮੁਕਾਬਲੇ: ਦੋ ਟਾਰਗੇਟਾਂ ਲਈ ਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਦੀ ਜਿਆਮਿਤਿਕ ਔਸਤ ਥਰੂਪੁੱਟ 16.5x ਵਧੀ, ਡੀਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ 10.8x ਵਧੀ, ਮੂਲ ਆਕਾਰ 57.5% ਘਟਿਆ
- `core/json` ਦੇ ਮੁਕਾਬਲੇ: ਦੋ ਟਾਰਗੇਟਾਂ ਲਈ ਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਦੀ ਜਿਆਮਿਤਿਕ ਔਸਤ ਥਰੂਪੁੱਟ 23.6x ਵਧੀ, ਡੀਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ 28.8x ਵਧੀ, ਮੂਲ ਆਕਾਰ 87.6% ਘਟਿਆ

![MoonBit ਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਅਤੇ ਡੀਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਥਰੂਪੁੱਟ ਦੀ ਤੁਲਨਾ（Native ਅਤੇ Wasm-GC）](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit ਦੇ ਕੋਡਿੰਗ ਆਕਾਰ ਦੀ ਤੁਲਨਾ (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- `moonbitlang/protobuf` ਦੇ ਮੁਕਾਬਲੇ ਜਿਆਮਿਤਿਕ ਔਸਤ ਥਰੂਪੁੱਟ ਵਿੱਚ ਵਾਧਾ: ਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ 31.0x, ਡੀਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ 8.9x
- `core/json` ਦੇ ਮੁਕਾਬਲੇ ਜਿਆਮਿਤਿਕ ਔਸਤ ਥਰੂਪੁੱਟ ਵਿੱਚ ਵਾਧਾ: ਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ 33.1x, ਡੀਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ 26.7x

- `log`（10 ਹਜ਼ਾਰ ਸੰਰਚਿਤ ਲੌਗ ਐਂਟਰੀਆਂ）: ਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਥਰੂਪੁੱਟ `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; ਡੀਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਥਰੂਪੁੱਟ `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh`（25 ਹਜ਼ਾਰ 3D ਤਿਕੋਣ）: ਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਥਰੂਪੁੱਟ `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; ਡੀਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਥਰੂਪੁੱਟ `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata`（500 ਨੈਸਟੇਡ ਖਿਡਾਰੀ ਪ੍ਰੋਫਾਈਲ）: ਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਥਰੂਪੁੱਟ `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; ਡੀਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਥਰੂਪੁੱਟ `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48`（1000 ਐਨਟਿਟੀ ਅੱਪਡੇਟ）: ਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਥਰੂਪੁੱਟ `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; ਡੀਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਥਰੂਪੁੱਟ `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- `moonbitlang/protobuf` ਦੇ ਮੁਕਾਬਲੇ ਜਿਆਮਿਤਿਕ ਔਸਤ ਥਰੂਪੁੱਟ ਵਿੱਚ ਵਾਧਾ: ਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ 8.8x, ਡੀਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ 13.0x
- `core/json` ਦੇ ਮੁਕਾਬਲੇ ਜਿਆਮਿਤਿਕ ਔਸਤ ਥਰੂਪੁੱਟ ਵਿੱਚ ਵਾਧਾ: ਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ 16.8x, ਡੀਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ 31.1x

- `log`（10 ਹਜ਼ਾਰ ਸੰਰਚਿਤ ਲੌਗ ਐਂਟਰੀਆਂ）: ਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਥਰੂਪੁੱਟ `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; ਡੀਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਥਰੂਪੁੱਟ `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh`（25 ਹਜ਼ਾਰ 3D ਤਿਕੋਣ）: ਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਥਰੂਪੁੱਟ `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; ਡੀਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਥਰੂਪੁੱਟ `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata`（500 ਨੈਸਟੇਡ ਖਿਡਾਰੀ ਪ੍ਰੋਫਾਈਲ）: ਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਥਰੂਪੁੱਟ `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; ਡੀਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਥਰੂਪੁੱਟ `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48`（1000 ਐਨਟਿਟੀ ਅੱਪਡੇਟ）: ਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਥਰੂਪੁੱਟ `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; ਡੀਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਥਰੂਪੁੱਟ `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### ਕੋਡਿੰਗ ਆਕਾਰ ਅਤੇ ਨਿਰਧਾਰਤ ਸੰਖੇਪ

- `log` (10 ਹਜ਼ਾਰ ਸੰਰਚਿਤ ਲੌਗ): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (59.4% ਦੀ ਬਚਤ), `json` 1.76 MiB (80.5% ਦੀ ਬਚਤ)
- `mesh` (25 ਹਜ਼ਾਰ 3D ਤਿਕੋਣ): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (40.0% ਦੀ ਬਚਤ), `json` 7.47 MiB (86.6% ਦੀ ਬਚਤ)
- `minecraft_savedata`（500 ਨੈਸਟੇਡ ਖਿਡਾਰੀ ਪ੍ਰੋਫ਼ਾਈਲਾਂ）：`icode` 168.1 KiB（172086 B，fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（72.0% ਬਚਤ），`json` 1.64 MiB（90.0% ਬਚਤ）
- `mk48`（1 ਹਜ਼ਾਰ ਐਂਟਿਟੀ ਅੱਪਡੇਟਾਂ）：`icode` 856.1 KiB（876601 B，fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（52.2% ਬਚਤ），`json` 9.21 MiB（90.9% ਬਚਤ）
