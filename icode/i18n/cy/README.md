# anydb/icode

Llyfrgell MoonBit ar gyfer dilyniad a dadilyniad binara colofnol, yn anelu at Native (LLVM) a Wasm-GC, sy'n cadw cydwyneiddio dewin-i-dein ar y protocol dewin trefn fein isaf gyda fersiwn Rust o `icode` a fersiwn JS o `@i18n.site/icode`.

Ailstrwythir meysydd o'r un math yn ôl colofnau, gan gyfuno cywasgu bitiau, atgyweirio eithriadau PFOR, geiriadur segmentau llinynnau a sianeli v128 SIMD / sgalar, gan gydbwyso cynnyrch uchel a maint codiadau isel.

## Gosod a chyfluniad

Ychwanegwch ddibyniaethau amser rhedeg i'r prosiect a gosodwch yr offeryn llinell golygfa ar gyfer cynhyrchu cod:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Yn cyfeiriadur y pecyn sydd angen codio a dadgodio, cyflunwch `moon.pkg` (gan ddefnyddio gofod enwau nodweddion offer allanol MoonBit `#icode.*`; dim rhybudd gan y cyfieithydd, heb angen diffodd unrhyw rhybudd):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Dechrau'n gyflym

Ar strwythur neu enum, nodwch `#icode._` (neu nodwch `#icode.encode` / `#icode.decode` ar wahân):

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

Rhedwch `icode-gen` i gynhyrchu cod codio a dadgodio `*.icode.mbt` yn yr un cyfeiriadur (defnyddiwch `icode-gen --check` ar gyfer modd gwirio CI):

```bash
icode-gen
icode-gen --check
```

Yn y cod busnes, dilyniwch neu ddadilyniwch yn uniongyrchol:

```moonbit
// Codio a dadgodio'n uniongyrchol
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Aildefnyddiwch y byffer allbwn i leihau neilltuad cof
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Pennwch derfyn uchaf ar hyd dadgodio (i atal mewnbwn gormodol niweidiol)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Cyfansoddiad y modiwlau

- `anydb/icode/lib`: y rhediwr binara colofnol hanfodol (`Encode`, `Decode`, `Out`, `IcodeError`, a'r dadgodwyr cywasgu SIMD a sgalar)
- `anydb/icode/ast`: llyfrgell dadansoddiad cystrawen a chynhyrchu cod `#icode.*` sy'n seiliedig ar `moonbitlang/parser`
- `anydb/icode/icode-gen`: offeryn cynhyrchu cod annibynnol gweithredadwy `icode-gen`, sy'n sganio'r cod ffynhonnell ac yn cynhyrchu `*.icode.mbt`

## Gwerthusiad perfformiad

Ar sail pedwar set feincnodau, sef `log`, `mesh`, `minecraft_savedata` a `mk48`, cymharwch `moonbitlang/protobuf` swyddogol a `@json` ar Native (Apple M2 Max) a Wasm-GC (moonrun release):

- O'i gymharu â `moonbitlang/protobuf`: mae cynnyrch dwyso cyfartaledd geometrig ar y ddau darged wedi cynyddu 16.5x (Native 31.0x, Wasm-GC 8.8x), mae dadwyso wedi gwella 10.8x (Native 8.9x, Wasm-GC 13.0x), mae'r maint gwreiddiol wedi gostwng 57.5%
- O'i gymharu â `core/json`: mae cynnyrch dwyso cyfartaledd geometrig ar y ddau darged wedi cynyddu 23.6x (Native 33.1x, Wasm-GC 16.8x), mae dadwyso wedi gwella 28.8x (Native 26.7x, Wasm-GC 31.1x), mae'r maint gwreiddiol wedi gostwng 87.6%

![Cymhariaeth cynnyrch dwyso a dadwyso MoonBit (Native a Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Cymhariaeth maint codiadau MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
