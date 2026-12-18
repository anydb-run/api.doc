ដោយផ្អែកលើសំណុំទិន្នន័យ 4 ក្រុមពី [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark)（`log`、`mesh`、`minecraft_savedata`、`mk48`） នៅលើ Native（Apple M2 Max） និង Wasm-GC（moonrun release） ប្រៀបធៀប `icode` ជាមួយ `moonbitlang/protobuf` ផ្លូវការ និងស្តង់ដារ `@json`៖

- បើធៀបនឹង `moonbitlang/protobuf`៖ ប្រសិទ្ធភាពមធ្យមធរណីមាត្រសេរីយ៉ាល់កម្មគោលដៅពីរកើនឡើង 16.5x ដេសេរីយ៉ាល់កម្មកើនឡើង 10.8x ទំហំដើមថយចុះ 57.5%
- បើធៀបនឹង `core/json`៖ ប្រសិទ្ធភាពមធ្យមធរណីមាត្រសេរីយ៉ាល់កម្មគោលដៅពីរកើនឡើង 23.6x ដេសេរីយ៉ាល់កម្មកើនឡើង 28.8x ទំហំដើមថយចុះ 87.6%

![ការប្រៀបធៀបប្រសិទ្ធភាពសេរីយ៉ាល់កម្ម និងដេសេរីយ៉ាល់កម្ម MoonBit (Native និង Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![ការប្រៀបធៀបទំហំកូដរបស់ MoonBit（icode、moonbitlang/protobuf、JSON）](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native（Apple M2 Max · aarch64 · SIMD）

- បើធៀបនឹង `moonbitlang/protobuf` ប្រសិទ្ធភាពមធ្យមធរណីមាត្រកើនឡើង៖ សេរីយ៉ាល់កម្ម 31.0x ដេសេរីយ៉ាល់កម្ម 8.9x
- បើធៀបនឹង `core/json` ប្រសិទ្ធភាពមធ្យមធរណីមាត្រកើនឡើង៖ សេរីយ៉ាល់កម្ម 33.1x ដេសេរីយ៉ាល់កម្ម 26.7x

- `log` (រឿងកត់ត្រាស្ត្រាក់ទ្រ 10,000)៖ ប្រសិទ្ធភាពសេរីយ៉ាល់កម្ម `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; ប្រសិទ្ធភាពដេសេរីយ៉ាល់កម្ម `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (ត្រីកោណ 3D 25,000)៖ ប្រសិទ្ធភាពសេរីយ៉ាល់កម្ម `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; ប្រសិទ្ធភាពដេសេរីយ៉ាល់កម្ម `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (ស្ថាប័នអ្នកលេងស្ទួន 500)៖ ប្រសិទ្ធភាពសេរីយ៉ាល់កម្ម `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; ប្រសិទ្ធភាពដេសេរីយ៉ាល់កម្ម `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (ការធ្វើបច្ចុប្បន្នភាពអង្គធាតុ 1,000)៖ ប្រសិទ្ធភាពសេរីយ៉ាល់កម្ម `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; ប្រសិទ្ធភាពដេសេរីយ៉ាល់កម្ម `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC（moonrun · release）

- បើធៀបនឹង `moonbitlang/protobuf` ប្រសិទ្ធភាពមធ្យមធរណីមាត្រកើនឡើង៖ សេរីយ៉ាល់កម្ម 8.8x ដេសេរីយ៉ាល់កម្ម 13.0x
- បើធៀបនឹង `core/json` ប្រសិទ្ធភាពមធ្យមធរណីមាត្រកើនឡើង៖ សេរីយ៉ាល់កម្ម 16.8x ដេសេរីយ៉ាល់កម្ម 31.1x

- `log` (រឿងកត់ត្រាស្ត្រាក់ទ្រ 10,000)៖ ប្រសិទ្ធភាពសេរីយ៉ាល់កម្ម `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; ប្រសិទ្ធភាពដេសេរីយ៉ាល់កម្ម `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (ត្រីកោណ 3D 25,000)៖ ប្រសិទ្ធភាពសេរីយ៉ាល់កម្ម `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; ប្រសិទ្ធភាពដេសេរីយ៉ាល់កម្ម `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (ស្ថាប័នអ្នកលេងស្ទួន 500)៖ ប្រសិទ្ធភាពសេរីយ៉ាល់កម្ម `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; ប្រសិទ្ធភាពដេសេរីយ៉ាល់កម្ម `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (ការធ្វើបច្ចុប្បន្នភាពអង្គធាតុ 1,000)៖ ប្រសិទ្ធភាពសេរីយ៉ាល់កម្ម `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; ប្រសិទ្ធភាពដេសេរីយ៉ាល់កម្ម `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### ទំហំកូដ និងសម្គាល់កំណត់ច្បាស់

- `log`（ឡូករចនាសម្ព័ន្ធ 1 ម៉ឺន）៖ `icode` 351.4 KiB（359805 B，fnv64 `4656c3b0436bcfb2`），`protobuf` 864.9 KiB（សន្សំ 59.4%），`json` 1.76 MiB（សន្សំ 80.5%）
- `mesh`（ត្រីកោណ 3D ចំនួន 2.5 ម៉ឺន）៖ `icode` 1.00 MiB（1050106 B，fnv64 `cdc60e698f493558`），`protobuf` 1.67 MiB（សន្សំ 40.0%），`json` 7.47 MiB（សន្សំ 86.6%）
- `minecraft_savedata`（500 ឯកសារកំណត់ទិន្នន័យអ្នកលេងដែលបង្កប់）：`icode` 168.1 KiB（172086 B，fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（កាត់បន្ថយ 72.0%），`json` 1.64 MiB（កាត់បន្ថយ 90.0%）
- `mk48`（1,000 ការធ្វើបច្ចុប្បន្នភាពអង្គភាព）：`icode` 856.1 KiB（876601 B，fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（កាត់បន្ថយ 52.2%），`json` 9.21 MiB（កាត់បន្ថយ 90.9%）
