# anydb/icode

Native（LLVM）සහ Wasm-GC යන ඉලක්ක දෙකටම ඉලක්ක කරන MoonBit තීරුමය බයිනරි සර්‍යලයිස් කිරීම සහ ඩීසර්‍යලයිස් කිරීමේ පුස්තකාලයකි. Rust සංස්කරණයේ `icode` සහ JS සංස්කරණයේ `@i18n.site/icode` සමඟ little-endian වයර් ප්‍රොටෝකෝලය අනුව බයිට් මට්ටමින් අන්තර්ක්‍රියාකාරී වේ.

එකම වර්ගයේ ක්ෂේත්‍ර තීරු අනුව ප්‍රතිසංවිධානය කර, බිටු සම්පීඩනය, PFOR අපවාද නිවැරදි කිරීම, පෙළ කොටස් ශබ්දකෝෂය සහ v128 SIMD / ස්කේලර් නාලිකා ඒකාබද්ධ කර, ඉහළ ත්‍රාහය සහ අඩු කේතන ප්‍රමාණය යන දෙකම සපයයි.

## ස්ථාපනය සහ සැකසුම

ව්‍යාපෘතියට රන්ටයිම් රඳකරු එක් කර, කේත ජනනය කිරීමේ පණිවිඩ පේළි මෙවලම ස්ථාපනය කරන්න:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

කේතනය හෝ විකේතනය අවශ්‍ය පැකේජ දිරැක්ටරියේ `moon.pkg` සකස් කරන්න (MoonBit බාහිර මෙවලම් ගුණාංග නාම අවකාශය `#icode.*` භාවිතයෙන්, සංග්‍රාහකයෙන් කිසිදු අනතුරු ඇඟවීමක් නොලැබෙන බැවින් කිසිදු අනතුරු ඇඟවීමක් අක්‍රිය කිරීමට අවශ්‍ය නැත):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## ඉක්මන් ආරම්භය

ව්‍යුහයක් හෝ ඝටකයක් මත `#icode._` සලකුණු කරන්න (හෝ `#icode.encode` / `#icode.decode` වෙනම සලකුණු කරන්න):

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

`icode-gen` ක්‍රියාත්මක කර එම අඩවියේ `*.icode.mbt` කේතන-ඩීකේතන කේතය ජනනය කරන්න（CI පරීක්ෂණ ආකාරය සඳහා `icode-gen --check` භාවිත කරන්න）:

```bash
icode-gen
icode-gen --check
```

ව්‍යාපාරික කේතය තුළ සෘජුවම සර්‍යලයිස් හෝ ඩීසර්‍යලයිස් කරන්න:

```moonbit
// සෘජු කේතනය සහ ඩීකේතනය
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// මතක වෙන්කිරීම් අඩු කිරීමට ආදාන බෆර් යළි භාවිත කිරීම
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// අභිරුචි ඩීකේතන දිග සීමාව（දුෂ්ට විකෘති ආදානවලට එරෙහිව）
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## මොඩියුල් සංරචන

- `anydb/icode/lib`: ප්‍රධාන තීරුමය බයිනරි රන්ටයිම් කොටස（`Encode`、`Decode`、`Out`、`IcodeError`、SIMD සහ ස්කේලර් සම්පීඩන ඩීකෝඩර්）
- `anydb/icode/ast`: `moonbitlang/parser` මත පදනම් වූ `#icode.*` වාක්‍ය විද්‍යා විශ්ලේෂණය සහ කෝඩ් ජනක පුස්තකාලය
- `anydb/icode/icode-gen`: ස්වාධීනව ක්‍රියාත්මක කළ හැකි කේත ජනක මෙවලම `icode-gen` වන අතර, මූල කේතය ස්කෑන් කර `*.icode.mbt` ජනනය කරයි

## කාර්යසාධන ඇගයීම

`log`、`mesh`、`minecraft_savedata`、`mk48` යන පදනම් කට්ටල හතර මත පදනම්ව, Native（Apple M2 Max） සහ Wasm-GC（moonrun release） යටතේ නිල `moonbitlang/protobuf` සහ `@json` සමඟ සංසන්දනය කරයි:

- `moonbitlang/protobuf` සමඟ සසඳන විට: ද්වි-ලක්ෂ්‍ය සංකේතනයේ ජ්‍යාමිතික මධ්‍යන්‍ය උපයෝගිතාව 16.5x ඉහළ ගොස් ඇත (Native 31.0x, Wasm-GC 8.8x), විකේතනය 10.8x ඉහළ ගොස් ඇත (Native 8.9x, Wasm-GC 13.0x), මූලික ප්‍රමාණය 57.5% අඩු වී ඇත
- `core/json` සමඟ සසඳන විට: ද්වි-ලක්ෂ්‍ය සංකේතනයේ ජ්‍යාමිතික මධ්‍යන්‍ය උපයෝගිතාව 23.6x ඉහළ ගොස් ඇත (Native 33.1x, Wasm-GC 16.8x), විකේතනය 28.8x ඉහළ ගොස් ඇත (Native 26.7x, Wasm-GC 31.1x), මූලික ප්‍රමාණය 87.6% අඩු වී ඇත

![MoonBit සංකේතනය සහ විකේතනයේ උපයෝගිතා සංසන්දනය (Native සහ Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit කේතන ප්‍රමාණ සංසන්දනය（icode、moonbitlang/protobuf、JSON）](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
