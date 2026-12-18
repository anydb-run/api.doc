[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) પર આધારિત ચાર ડેટાસેટ સમૂહો (`log`, `mesh`, `minecraft_savedata`, `mk48`), Native (Apple M2 Max) અને Wasm-GC (moonrun release) પર, `icode` ની તુલના સત્તાવાર `moonbitlang/protobuf` અને સ્ટાન્ડર્ડ લાઇબ્રેરી `@json` સાથે કરવામાં આવી છે:

- `moonbitlang/protobuf` ની સરખામણીમાં: ડ્યુઅલ-ટાર્ગેટ સિરિયલાઇઝેશનનું ભૂજમ ઘનમધ્ય થ્રુપુટ 16.5x વધ્યું, ડીસિયલાઇઝેશન 10.8x વધ્યું, મૂળ કદ 57.5% ઘટ્યું
- `core/json` ની સરખામણીમાં: ડ્યુઅલ-ટાર્ગેટ સિરિયલાઇઝેશનનું ભૂજમ ઘનમધ્ય થ્રુપુટ 23.6x વધ્યું, ડીસિયલાઇઝેશન 28.8x વધ્યું, મૂળ કદ 87.6% ઘટ્યું

![MoonBit સિરિયલાઇઝેશન અને ડીસિયલાઇઝેશન થ્રુપુટ સરખામણી (Native અને Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit એન્કોડિંગ કદની તુલના (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- `moonbitlang/protobuf` ની સરખામણીમાં ભૂજમ ઘનમધ્ય થ્રુપુટ વધારો: સિરિયલાઇઝેશન 31.0x, ડીસિયલાઇઝેશન 8.9x
- `core/json` ની સરખામણીમાં ભૂજમ ઘનમધ્ય થ્રુપુટ વધારો: સિરિયલાઇઝેશન 33.1x, ડીસિયલાઇઝેશન 26.7x

- `log` (10 હજાર સંરચિત લોગ એન્ટ્રી): સિરિયલાઇઝેશન થ્રુપુટ `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; ડીસિયલાઇઝેશન થ્રુપુટ `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (25 હજાર 3D ત્રિકોણ): સિરિયલાઇઝેશન થ્રુપુટ `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; ડીસિયલાઇઝેશન થ્રુપુટ `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (500 નેસ્ટેડ પ્લેયર પ્રોફાઇલ): સિરિયલાઇઝેશન થ્રુપુટ `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; ડીસિયલાઇઝેશન થ્રુપુટ `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (1000 એન્ટિટી અપડેટ): સિરિયલાઇઝેશન થ્રુપુટ `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; ડીસિયલાઇઝેશન થ્રુપુટ `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- `moonbitlang/protobuf` ની સરખામણીમાં ભૂજમ ઘનમધ્ય થ્રુપુટ વધારો: સિરિયલાઇઝેશન 8.8x, ડીસિયલાઇઝેશન 13.0x
- `core/json` ની સરખામણીમાં ભૂજમ ઘનમધ્ય થ્રુપુટ વધારો: સિરિયલાઇઝેશન 16.8x, ડીસિયલાઇઝેશન 31.1x

- `log` (10 હજાર સંરચિત લોગ એન્ટ્રી): સિરિયલાઇઝેશન થ્રુપુટ `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; ડીસિયલાઇઝેશન થ્રુપુટ `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (25 હજાર 3D ત્રિકોણ): સિરિયલાઇઝેશન થ્રુપુટ `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; ડીસિયલાઇઝેશન થ્રુપુટ `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (500 નેસ્ટેડ પ્લેયર પ્રોફાઇલ): સિરિયલાઇઝેશન થ્રુપુટ `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; ડીસિયલાઇઝેશન થ્રુપુટ `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (1000 એન્ટિટી અપડેટ): સિરિયલાઇઝેશન થ્રુપુટ `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; ડીસિયલાઇઝેશન થ્રુપુટ `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### એન્કોડિંગ કદ અને નિર્ધારિત સારાંશ

- `log` (10 હજાર સંરચિત લૉગ એન્ટ્રીઓ): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (59.4% બચત), `json` 1.76 MiB (80.5% બચત)
- `mesh` (25 હજાર 3D ત્રિકોણો): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (40.0% બચત), `json` 7.47 MiB (86.6% બચત)
- `minecraft_savedata`（500 ગેસ્ટિત ખેલાડી પ્રોફાઇલ）：`icode` 168.1 KiB（172086 B，fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（બચત 72.0%），`json` 1.64 MiB（બચત 90.0%）
- `mk48`（1 હજાર એન્ટિટી અપડેટ）：`icode` 856.1 KiB（876601 B，fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（બચત 52.2%），`json` 9.21 MiB（બચત 90.9%）
