Kwa kutegemeza vikundi vinne vya data kutoka [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`), chini ya Native (Apple M2 Max) na Wasm-GC (moonrun release), `icode` imelinganishwa na `moonbitlang/protobuf` rasmi na `@json` ya maktaba sanifu:

- Ikilinganisha na `moonbitlang/protobuf`: wastani wa kijometri wa kiwango cha usafirishaji wa malengo mawili umeongezeka kwa 16.5x; kiwango cha usafirishaji kinyume umeongezeka kwa 10.8x; ukubwa wa awali umepungua kwa 57.5%
- Ikilinganisha na `core/json`: wastani wa kijometri wa kiwango cha usafirishaji wa malengo mawili umeongezeka kwa 23.6x; kiwango cha usafirishaji kinyume umeongezeka kwa 28.8x; ukubwa wa awali umepungua kwa 87.6%

![Ulinganishaji wa kiwango cha usafirishaji na usafirishaji kinyume wa MoonBit (Native na Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Ulinganisho wa ukubwa wa uwekaji msimbaji wa MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Ongezeko la wastani wa kijometri wa kiwango ikilinganisha na `moonbitlang/protobuf`: usafirishaji 31.0x; usafirishaji kinyume 8.9x
- Ongezeko la wastani wa kijometri wa kiwango ikilinganisha na `core/json`: usafirishaji 33.1x; usafirishaji kinyume 26.7x

- `log` (jumbe 10,000 zilizopangwa): kiwango cha usafirishaji `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; kiwango cha usafirishaji kinyume `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (vipingamvili 25,000 vya 3D): kiwango cha usafirishaji `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; kiwango cha usafirishaji kinyume `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (faili 500 za wachezaji zilizofungamanishwa): kiwango cha usafirishaji `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; kiwango cha usafirishaji kinyume `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (sasisho 1,000 vya viumbe): kiwango cha usafirishaji `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; kiwango cha usafirishaji kinyume `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- Ongezeko la wastani wa kijometri wa kiwango ikilinganisha na `moonbitlang/protobuf`: usafirishaji 8.8x; usafirishaji kinyume 13.0x
- Ongezeko la wastani wa kijometri wa kiwango ikilinganisha na `core/json`: usafirishaji 16.8x; usafirishaji kinyume 31.1x

- `log` (jumbe 10,000 zilizopangwa): kiwango cha usafirishaji `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; kiwango cha usafirishaji kinyume `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (vipingamvili 25,000 vya 3D): kiwango cha usafirishaji `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; kiwango cha usafirishaji kinyume `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (faili 500 za wachezaji zilizofungamanishwa): kiwango cha usafirishaji `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; kiwango cha usafirishaji kinyume `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (sasisho 1,000 vya viumbe): kiwango cha usafirishaji `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; kiwango cha usafirishaji kinyume `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### Ukubwa wa uwekaji msimbaji na muhtasari thabiti

- `log` (kumbukumbu zilizopangwa 10,000): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (imeokoa 59.4%), `json` 1.76 MiB (imeokoa 80.5%)
- `mesh` (trayangeli za 3D 25,000): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (imeokoa 40.0%), `json` 7.47 MiB (imeokoa 86.6%)
- `minecraft_savedata` (faili 500 za wachezaji zilizofungamanishwa): `icode` 168.1 KiB (172086 B, fnv64 `ccb4ad8c8fd59e6a`), `protobuf` 599.2 KiB (kupungua 72.0%), `json` 1.64 MiB (kupungua 90.0%)
- `mk48` (sasisho 1,000 vya viumbe): `icode` 856.1 KiB (876601 B, fnv64 `379d8bf345a2631c`), `protobuf` 1.75 MiB (kupungua 52.2%), `json` 9.21 MiB (kupungua 90.9%)
