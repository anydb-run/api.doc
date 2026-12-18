[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) ఆధారంగా నాలుగు డేటాసెట్‌లు（`log`, `mesh`, `minecraft_savedata`, `mk48`）ఉపయోగించి, Native（Apple M2 Max）మరియు Wasm-GC（moonrun release）పరిస్థితుల్లో `icode`ను అధికారిక `moonbitlang/protobuf` మరియు ప్రామాణిక లైబ్రరీ `@json`తో పోల్చారు:

- `moonbitlang/protobuf`తో పోలిస్తే: డ్యూయల్-టార్గెట్ సీరియలైజేషన్ జ్యామితీయ సగటు థ్రూపుట్ 16.5x పెరిగింది, డీసీరియలైజేషన్ 10.8x పెరిగింది, మూల పరిమాణం 57.5% తగ్గింది
- `core/json`తో పోలిస్తే: డ్యూయల్-టార్గెట్ సీరియలైజేషన్ జ్యామితీయ సగటు థ్రూపుట్ 23.6x పెరిగింది, డీసీరియలైజేషన్ 28.8x పెరిగింది, మూల పరిమాణం 87.6% తగ్గింది

![MoonBit సీరియలైజేషన్ మరియు డీసీరియలైజేషన్ థ్రూపుట్ పోలిక (Native మరియు Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit ఎన్‌కోడింగ్ పరిమాణ పోలిక（icode, moonbitlang/protobuf, JSON）](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native（Apple M2 Max · aarch64 · SIMD）

- `moonbitlang/protobuf`తో పోలిస్తే జ్యామితీయ సగటు థ్రూపుట్ పెరుగుదల: సీరియలైజేషన్ 31.0x, డీసీరియలైజేషన్ 8.9x
- `core/json`తో పోలిస్తే జ్యామితీయ సగటు థ్రూపుట్ పెరుగుదల: సీరియలైజేషన్ 33.1x, డీసీరియలైజేషన్ 26.7x

- `log` (10,000 స్ట్రక్చర్డ్ లాగ్ ఎంట్రీలు): సీరియలైజేషన్ థ్రూపుట్ `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; డీసీరియలైజేషన్ థ్రూపుట్ `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (25,000 3D త్రిభుజాలు): సీరియలైజేషన్ థ్రూపుట్ `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; డీసీరియలైజేషన్ థ్రూపుట్ `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (500 నెస్టెడ్ ప్లేయర్ ప్రొఫైల్‌లు): సీరియలైజేషన్ థ్రూపుట్ `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; డీసీరియలైజేషన్ థ్రూపుట్ `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (1,000 ఎంటిటీ అప్‌డేట్‌లు): సీరియలైజేషన్ థ్రూపుట్ `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; డీసీరియలైజేషన్ థ్రూపుట్ `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC（moonrun · release）

- `moonbitlang/protobuf`తో పోలిస్తే జ్యామితీయ సగటు థ్రూపుట్ పెరుగుదల: సీరియలైజేషన్ 8.8x, డీసీరియలైజేషన్ 13.0x
- `core/json`తో పోలిస్తే జ్యామితీయ సగటు థ్రూపుట్ పెరుగుదల: సీరియలైజేషన్ 16.8x, డీసీరియలైజేషన్ 31.1x

- `log` (10,000 స్ట్రక్చర్డ్ లాగ్ ఎంట్రీలు): సీరియలైజేషన్ థ్రూపుట్ `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; డీసీరియలైజేషన్ థ్రూపుట్ `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (25,000 3D త్రిభుజాలు): సీరియలైజేషన్ థ్రూపుట్ `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; డీసీరియలైజేషన్ థ్రూపుట్ `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (500 నెస్టెడ్ ప్లేయర్ ప్రొఫైల్‌లు): సీరియలైజేషన్ థ్రూపుట్ `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; డీసీరియలైజేషన్ థ్రూపుట్ `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (1,000 ఎంటిటీ అప్‌డేట్‌లు): సీరియలైజేషన్ థ్రూపుట్ `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; డీసీరియలైజేషన్ థ్రూపుట్ `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### ఎన్‌కోడింగ్ పరిమాణం మరియు నిర్ణయాత్మక సారాంశం

- `log`（10 వేల నిర్మాణాత్మక లాగ్‌లు）: `icode` 351.4 KiB（359805 B, fnv64 `4656c3b0436bcfb2`）, `protobuf` 864.9 KiB（59.4% ఆదా）, `json` 1.76 MiB（80.5% ఆదా）
- `mesh`（25 వేల 3D త్రిభుజాలు）: `icode` 1.00 MiB（1050106 B, fnv64 `cdc60e698f493558`）, `protobuf` 1.67 MiB（40.0% ఆదా）, `json` 7.47 MiB（86.6% ఆదా）
- `minecraft_savedata`（500 నెస్టెడ్ ప్లేయర్ ప్రొఫైల్‌లు）：`icode` 168.1 KiB（172086 B，fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（ఆదా 72.0%），`json` 1.64 MiB（ఆదా 90.0%）
- `mk48`（1 వేల ఎంటిటీ అప్‌డేట్‌లు）：`icode` 856.1 KiB（876601 B，fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（ఆదా 52.2%），`json` 9.21 MiB（ఆదా 90.9%）
