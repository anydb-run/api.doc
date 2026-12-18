# anydb/icode

MoonBit библиотека за бинарна серијализација и десеријализација по колони, насочена кон Native (LLVM) и Wasm-GC, со побайт-побайт интероперабилна малокрајна линиска протока во однос на Rust верзијата `icode` и JS верзијата `@i18n.site/icode`.

Полемите од иста категорија се реорганизирани по колони, комбинирани со битовска компресија, PFOR исправка на исклучоци, сегментиран речник на низи и v128 SIMD / скаларни канали, што овозможува висока проточност и мал обем на кодирање.

## Инсталација и конфигурација

Додадете ја зависноста за време на извршување во проектот и инсталирајте ја командната алатка за генерирање код:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Во директоријумот на пакетот за кој е потребно кодирање и декодирање, конфигурирајте `moon.pkg` (со простор на имиња за атрибути на надворешни алатки на MoonBit `#icode.*`; компијаторот не дава предупредувања и не е потребно да се исклучуваат аларми):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Брз почеток

На структурата или енуменот додадете ја ознаката `#icode._` (или одделно `#icode.encode` / `#icode.decode`):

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

Извршете `icode-gen` за да генерирате код за кодирање и декодирање `*.icode.mbt` во истото директориум (за CI режим на проверка користете `icode-gen --check`):

```bash
icode-gen
icode-gen --check
```

Директно серијализирајте или десеријализирајте во деловниот код:

```moonbit
// Директно кодирање и декодирање
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Повторна употреба на излезниот бафер за намалување на доделувањето меморија
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Прилагодена горна граница на должината при декодирање (за заштита од злонамерни невалидни влезови)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Состав на модулите

- `anydb/icode/lib`: основен колони-базиран бинарен рунтајм (`Encode`, `Decode`, `Out`, `IcodeError`, SIMD и скаларни компресиски декодери)
- `anydb/icode/ast`: библиотека за парсирање синтакса на `#icode.*` и генерирање код, заснована на `moonbitlang/parser`
- `anydb/icode/icode-gen`: самостојна извршна алатка за генерирање код `icode-gen`, која ги сканира изворните кодови и генерира `*.icode.mbt`

## Оцена на перформансите

Врз основа на четири реперни набора — `log`, `mesh`, `minecraft_savedata` и `mk48` — споредба на официјалниот `moonbitlang/protobuf` и `@json` на Native (Apple M2 Max) и Wasm-GC (moonrun release):

- Во споредба со `moonbitlang/protobuf`: геометриската средина на пропусната моќност при серијализација на двете цели е зголемена за 16,5x (Native 31,0x, Wasm-GC 8,8x), при десеријализација за 10,8x (Native 8,9x, Wasm-GC 13,0x), изворниот обем е намален за 57,5%
- Во споредба со `core/json`: геометриската средина на пропусната моќност при серијализација на двете цели е зголемена за 23,6x (Native 33,1x, Wasm-GC 16,8x), при десеријализација за 28,8x (Native 26,7x, Wasm-GC 31,1x), изворниот обем е намален за 87,6%

![Споредба на пропусната моќност при серијализација и десеријализација во MoonBit (Native и Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Споредба на обемот на кодирање во MoonBit (icode, moonbitlang/protobuf и JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
