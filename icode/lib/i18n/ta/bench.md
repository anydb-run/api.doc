[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) இலக்கியத்தில் உள்ள நான்கு தரவுத்தொகுப்புகளை (`log`, `mesh`, `minecraft_savedata`, `mk48`) அடிப்படையாகக் கொண்டு, Native (Apple M2 Max) மற்றும் Wasm-GC (moonrun release) சூழல்களில் `icode`-ஐ அதிகாரப்பூர்வ `moonbitlang/protobuf` மற்றும் தரநிலை நூலகம் `@json` ஆகியவற்றுடன் ஒப்பிடுகிறோம்:

- `moonbitlang/protobuf`-ஐ ஒப்பிடும்போது: இரு இலக்குகளுக்கான சீரியலைசேஷன் ஜியோமெட்ரிக் சராசரி திறன் 16.5x உயர்வு, டீசீரியலைசேஷன் 10.8x உயர்வு, மூல கொள்ளளவு 57.5% குறைவு
- `core/json`-ஐ ஒப்பிடும்போது: இரு இலக்குகளுக்கான சீரியலைசேஷன் ஜியோமெட்ரிக் சராசரி திறன் 23.6x உயர்வு, டீசீரியலைசேஷன் 28.8x உயர்வு, மூல கொள்ளளவு 87.6% குறைவு

![MoonBit சீரியலைசேஷன் மற்றும் டீசீரியலைசேஷன் திறன் ஒப்பீடு (Native மற்றும் Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit குறியாக்கப் பரிமாண ஒப்பீடு (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- `moonbitlang/protobuf`-ஐ ஒப்பிடும்போதான ஜியோமெட்ரிக் சராசரி திறன் உயர்வு: சீரியலைசேஷன் 31.0x, டீசீரியலைசேஷன் 8.9x
- `core/json`-ஐ ஒப்பிடும்போதான ஜியோமெட்ரிக் சராசரி திறன் உயர்வு: சீரியலைசேஷன் 33.1x, டீசீரியலைசேஷன் 26.7x

- `log` (10,000 கட்டமைக்கப்பட்ட குறிப்பேடுகள்): சீரியலைசேஷன் திறன் `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; டீசீரியலைசேஷன் திறன் `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (25,000 3D முக்கோணங்கள்): சீரியலைசேஷன் திறன் `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; டீசீரியலைசேஷன் திறன் `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (500 உட்குடிசை வீரர் கோப்புகள்): சீரியலைசேஷன் திறன் `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; டீசீரியலைசேஷன் திறன் `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (1,000 உயிரின புதுப்பிப்புகள்): சீரியலைசேஷன் திறன் `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; டீசீரியலைசேஷன் திறன் `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- `moonbitlang/protobuf`-ஐ ஒப்பிடும்போதான ஜியோமெட்ரிக் சராசரி திறன் உயர்வு: சீரியலைசேஷன் 8.8x, டீசீரியலைசேஷன் 13.0x
- `core/json`-ஐ ஒப்பிடும்போதான ஜியோமெட்ரிக் சராசரி திறன் உயர்வு: சீரியலைசேஷன் 16.8x, டீசீரியலைசேஷன் 31.1x

- `log` (10,000 கட்டமைக்கப்பட்ட குறிப்பேடுகள்): சீரியலைசேஷன் திறன் `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; டீசீரியலைசேஷன் திறன் `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (25,000 3D முக்கோணங்கள்): சீரியலைசேஷன் திறன் `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; டீசீரியலைசேஷன் திறன் `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (500 உட்குடிசை வீரர் கோப்புகள்): சீரியலைசேஷன் திறன் `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; டீசீரியலைசேஷன் திறன் `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (1,000 உயிரின புதுப்பிப்புகள்): சீரியலைசேஷன் திறன் `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; டீசீரியலைசேஷன் திறன் `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### குறியாக்கப் பரிமாணம் மற்றும் நிச்சயத்தன்மை சுருக்கம்

- `log` (10,000 கட்டமைக்கப்பட்ட குறிப்பேடுகள்): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (59.4% மிச்சம்), `json` 1.76 MiB (80.5% மிச்சம்)
- `mesh` (25,000 3D முக்கோணங்கள்): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (40.0% மிச்சம்), `json` 7.47 MiB (86.6% மிச்சம்)
- `minecraft_savedata`（500 படித்தட்டு வீரர் கோப்புகள்）：`icode` 168.1 KiB（172086 B，fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（72.0% சேமிப்பு），`json` 1.64 MiB（90.0% சேமிப்பு）
- `mk48`（1 ஆயிரம் உயிரினப் புதுப்பிப்புகள்）：`icode` 856.1 KiB（876601 B，fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（52.2% சேமிப்பு），`json` 9.21 MiB（90.9% சேமிப்பு）
