# anydb/icode

MoonBit библиотека за колумну бинарну серијализацију и десеријализацију намењена истовремено Native (LLVM) и Wasm-GC циљевима, која одржава бајт-по-бајт компатибилан протокол са малим ендијанством са Rust верзијом `icode` и JS верзијом `@i18n.site/icode`.

Поља истог типа реорганизована су у колоне, уз примену битне компресије, PFOR поправке изузетака, сегментованог речника за ниске и v128 SIMD / скаларних канала, чиме се истовремено постижу висока пропусност и мали обим кодирања.

## Инсталација и конфигурација

Додајте зависности за време извршавања у пројекат и инсталирајте командну алатку за генерисање кода:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

У директоријуму пакета који захтева кодирање и декодирање конфигурисати `moon.pkg` (користећи простор имена атрибута спољних алата MoonBit-а `#icode.*`, компилятор не даје ниједно упозорење, није неопходно искључити ниједно обавештење):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Брзи почетак

На структуру или енумен додати атрибут `#icode._` (или засебно означити `#icode.encode` / `#icode.decode`):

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

Покрените `icode-gen` да бисте у истом директоријуму генерисали код за кодирање и декодирање у `*.icode.mbt` (у режиму CI провере користите `icode-gen --check`):

```bash
icode-gen
icode-gen --check
```

У пословном коду директно серијализујте или десеријализујте:

```moonbit
// Директно кодирање и декодирање
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Поновна употреба излазног бафера ради смањења алокације меморије
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Прилагођена горња граница дужине декодирања (заштита од злонамерних неисправних улаза)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Састав модула

- `anydb/icode/lib`: основни колумни бинарни радни систем (`Encode`, `Decode`, `Out`, `IcodeError`, као и SIMD и скаларни декодери за компресију)
- `anydb/icode/ast`: библиотека за парсирање синтаксе `#icode.*` и генерисање кода, заснована на `moonbitlang/parser`
- `anydb/icode/icode-gen`: самостална извршна алатка за генерисање кода `icode-gen`, која претражује изворни код и генерише `*.icode.mbt`

## Оцена перформанси

На основу четири скупа референтних тестова — `log`, `mesh`, `minecraft_savedata` и `mk48` — упоређују се званични `moonbitlang/protobuf` и `@json` на Native (Apple M2 Max) и Wasm-GC (moonrun release):

- У односу на `moonbitlang/protobuf`: геометријски просек пропусности серијализације на две циљне платформе повећан за 16.5x (Native 31.0x, Wasm-GC 8.8x), десеријализације за 10.8x (Native 8.9x, Wasm-GC 13.0x), сирови обим смањен за 57.5%
- У односу на `core/json`: геометријски просек пропусности серијализације на две циљне платформе повећан за 23.6x (Native 33.1x, Wasm-GC 16.8x), десеријализације за 28.8x (Native 26.7x, Wasm-GC 31.1x), сирови обим смањен за 87.6%

![Поређење пропусности серијализације и десеријализације у MoonBit-у (Native и Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

!Поређење обима кодирања у MoonBit-у (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
