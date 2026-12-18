Na základe štyroch súborov údajov z [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`) porovnávame `icode` s oficiálnym `moonbitlang/protobuf` a štandardnou knižnicou `@json` v prostredí Native (Apple M2 Max) a Wasm-GC (moonrun release):

- V porovnaní s `moonbitlang/protobuf`: geometrický priemer prietoku pri serializácii oboch cieľov vzrástol 16,5-krát, pri deserializácii 10,8-krát a pôvodná veľkosť sa znížila o 57,5 %
- V porovnaní s `core/json`: geometrický priemer prietoku pri serializácii oboch cieľov vzrástol 23,6-krát, pri deserializácii 28,8-krát a pôvodná veľkosť sa znížila o 87,6 %

![Porovnanie prietoku serializácie a deserializácie MoonBit (Native a Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Porovnanie veľkosti kódovania v MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Zvýšenie geometrického priemeru prietoku v porovnaní s `moonbitlang/protobuf`: serializácia 31,0-krát, deserializácia 8,9-krát
- Zvýšenie geometrického priemeru prietoku v porovnaní s `core/json`: serializácia 33,1-krát, deserializácia 26,7-krát

- `log` (10 000 štruktúrovaných záznamov denníka): prietok pri serializácii `icode` 2,34 tis. operácií/s / `protobuf` 56,3 operácií/s / `json` 106 operácií/s; prietok pri deserializácii `icode` 1,84 tis. operácií/s / `protobuf` 187 operácií/s / `json` 81,9 operácií/s
- `mesh` (25 000 3D trojuholníkov): prietok pri serializácii `icode` 749 operácií/s / `protobuf` 38,8 operácií/s / `json` 17,4 operácií/s; prietok pri deserializácii `icode` 823 operácií/s / `protobuf` 80,1 operácií/s / `json` 20,0 operácií/s
- `minecraft_savedata` (500 vnorených profilov hráčov): prietok pri serializácii `icode` 2,96 tis. operácií/s / `protobuf` 64,8 operácií/s / `json` 97,2 operácií/s; prietok pri deserializácii `icode` 1,95 tis. operácií/s / `protobuf` 189 operácií/s / `json` 79,5 operácií/s
- `mk48` (1 000 aktualizácií entít): prietok pri serializácii `icode` 657 operácií/s / `protobuf` 26,2 operácií/s / `json` 15,8 operácií/s; prietok pri deserializácii `icode` 311 operácií/s / `protobuf` 51,7 operácií/s / `json` 13,9 operácií/s

### Wasm-GC (moonrun · release)

- Zvýšenie geometrického priemeru prietoku v porovnaní s `moonbitlang/protobuf`: serializácia 8,8-krát, deserializácia 13,0-krát
- Zvýšenie geometrického priemeru prietoku v porovnaní s `core/json`: serializácia 16,8-krát, deserializácia 31,1-krát

- `log` (10 000 štruktúrovaných záznamov denníka): prietok pri serializácii `icode` 673 operácií/s / `protobuf` 63,9 operácií/s / `json` 80,5 operácií/s; prietok pri deserializácii `icode` 962 operácií/s / `protobuf` 109 operácií/s / `json` 64,5 operácií/s
- `mesh` (25 000 3D trojuholníkov): prietok pri serializácii `icode` 346 operácií/s / `protobuf` 54,3 operácií/s / `json` 11,9 operácií/s; prietok pri deserializácii `icode` 551 operácií/s / `protobuf` 39,9 operácií/s / `json` 12,0 operácií/s
- `minecraft_savedata` (500 vnorených profilov hráčov): prietok pri serializácii `icode` 900 operácií/s / `protobuf` 81,2 operácií/s / `json` 81,0 operácií/s; prietok pri deserializácii `icode` 2,00 tis. operácií/s / `protobuf` 101 operácií/s / `json` 57,5 operácií/s
- `mk48` (1 000 aktualizácií entít): prietok pri serializácii `icode` 253 operácií/s / `protobuf` 31,2 operácií/s / `json` 8,7 operácií/s; prietok pri deserializácii `icode` 309 operácií/s / `protobuf` 25,8 operácií/s / `json` 7,9 operácií/s

### Veľkosť kódovania a deterministické súhrny

- `log` (10 000 štruktúrovaných záznamov denníka): `icode` 351,4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864,9 KiB (úspora 59,4 %), `json` 1,76 MiB (úspora 80,5 %)
- `mesh` (25 000 3D trojuholníkov): `icode` 1,00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1,67 MiB (úspora 40,0 %), `json` 7,47 MiB (úspora 86,6 %)
- `minecraft_savedata` (500 vnožených hráčskych profilov): `icode` 168,1 KiB (172 086 B, fnv64 `ccb4ad8c8fd59e6a`), `protobuf` 599,2 KiB (úspora 72,0%), `json` 1,64 MiB (úspora 90,0%)
- `mk48` (1 000 aktualizácií entít): `icode` 856,1 KiB (876 601 B, fnv64 `379d8bf345a2631c`), `protobuf` 1,75 MiB (úspora 52,2%), `json` 9,21 MiB (úspora 90,9%)
