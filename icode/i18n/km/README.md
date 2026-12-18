# anydb/icode

បណ្ណាល័យ serialize និង deserialize ទិន្នន័យពីណេរីតាមស៊ុតសម្រាប់ MoonBit ដែលចង់ទៅសំដៅ Native (LLVM) និង Wasm-GC ទាំងពីរ រក្សាភាពត្រូវគ្នាតាម byte ម្នាក់ៗក្នុង wire protocol little-endian ជាមួយ `icode` កំណែ Rust និង `@i18n.site/icode` កំណែ JS។

ដែនដូចគ្នាត្រូវបានរៀបចំឡើងវិញតាមស៊ុត រួមបញ្ចូល bit compression PFOR exception patching string segmented dictionary និង បំពង់ v128 SIMD / scalar រួមប្រមូលអត្រា throughput ខ្ពស់ និង ទំហំ encoding តូច។

## ដំឡើង និង កំណត់

បន្ថែម dependency ពេលដំណើរការក្នុង project និង ដំឡើងឧបករណ៍ command line បង្កើតកូដ៖

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

ក្នុងឌីរ៉ិចទូរីប៉ាក់ដែលត្រូវការសេរីយ៉ាល់ និងដេសេរីយ៉ាល់ ចូរកំណត់រចនាសម្ព័ន្ធ `moon.pkg` (ប្រើលំហឈ្មោះលក្ខណៈសម្បត្តិឧបករណ៍ខាងក្រៅរបស់ MoonBit `#icode.*` កម្មវិធីកំណត់ច្បាស់ល្អិនមិនបង្ហាញការព្រមានណាមួយ មិនចាំបាច់បិទការព្រមានណាមួយទេ)៖

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## ចាប់ផ្តើមរហ័ស

ចូរបញ្ជាក់ `#icode._` នៅលើស្ត្រាក់ឈឺរ ឬអេនុម (ឬបញ្ជាក់ `#icode.encode` / `#icode.decode` ដោយឡែក)៖

```moonbit
#icode._
pub enum Kind {
  Sensor
  Gateway
}

#icode._
pub struct Metric {
  id : UInt
  kind : Kind
  label : String
  value : Float
}
```

ដំណើរការ `icode-gen` ដើម្បីបង្កើតកូដ encode/decode `*.icode.mbt` នៅក្នុងថតដូចគ្នា (របៀប CI ពិនិត្យ ប្រើ `icode-gen --check`)៖

```bash
icode-gen
icode-gen --check
```

serialize ឬ deserialize ដោយផ្ទាល់ក្នុងកូដអាជីវកម្ម៖

```moonbit
// encode និង decode ដោយផ្ទាល់
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// ប្រើ output buffer ឡើងវិញ ដើម្បីកាត់បន្ថយ memory allocation
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// កំណត់ដែនខ្ពស់បង់ប្រវែង decode ខ្លួនឯង (ការពារ input ខុសឥតធម្មតាពីព្យាបាល)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## រចនាសម្ព័ន្ធ module

- `anydb/icode/lib`៖ runtime ពីណេរីតាមស៊ុតដើម (`Encode` `Decode` `Out` `IcodeError` decoder SIMD និង scalar រួប)
- `anydb/icode/ast`៖ បណ្ណាល័យវិភាគស៊ីនតាក់ស៍ `#icode.*` និងកម្មវិធីបង្កើតកូដ ដែលផ្អែកលើ `moonbitlang/parser`
- `anydb/icode/icode-gen`៖ ឧបករណ៍បង្កើតកូដដាច់ដោយឡែក `icode-gen` ធ្វើការ scan កូដប្រភព និង បង្កើត `*.icode.mbt`

## វាយតម្លៃ performance

ផ្អែកលើ benchmark 4 ក្រុម `log` `mesh` `minecraft_savedata` `mk48` ប្រៀបធៀប `moonbitlang/protobuf` និង `@json` ផ្លូវការ ក្រោម Native (Apple M2 Max) និង Wasm-GC (moonrun release)៖

- បើធៀបនឹង `moonbitlang/protobuf`៖ ប្រសិទ្ធភាពមធ្យមធម្មជាតិគណិតវិទ្យានៃការសេរីយ៉ាល់គោលដៅទាំងពីរកើនឡើង 16.5x (Native 31.0x, Wasm-GC 8.8x) ការដេសេរីយ៉ាល់កើនឡើង 10.8x (Native 8.9x, Wasm-GC 13.0x) ទំហំដើមថយចុះ 57.5%
- បើធៀបនឹង `core/json`៖ ប្រសិទ្ធភាពមធ្យមធម្មជាតិគណិតវិទ្យានៃការសេរីយ៉ាល់គោលដៅទាំងពីរកើនឡើង 23.6x (Native 33.1x, Wasm-GC 16.8x) ការដេសេរីយ៉ាល់កើនឡើង 28.8x (Native 26.7x, Wasm-GC 31.1x) ទំហំដើមថយចុះ 87.6%

![ការប្រៀបធៀបប្រសិទ្ធភាពសេរីយ៉ាល់ និងដេសេរីយ៉ាល់របស់ MoonBit (Native និង Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![ប្រៀបធៀបទំហំ encoding MoonBit (icode moonbitlang/protobuf JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
