# anydb/icode

Bibliotekë MoonBit për serializim dhe deserializim binarë kolonarbër, e orientuar ndaj dy objektivave Native (LLVM) dhe Wasm-GC, e cila ruhet plotësisht ndërvepruese bajt pas bajti me versionin Rust të `icode` dhe versionin JS të `@i18n.site/icode` në protokol linje little-endian.

Fushat e të njëjtip lloji riorganizohen sipas kolonave, duke kombinuar kompresim bitor, korrigim anomalish PFOR, fjalor segmentor për vargje dhe kanale v128 SIMD / skalare, duke balancuar prodhimshmëri të lartë me vëllim të ulët kodimi.

## Instalimi dhe konfigurimi

Shtoni varësitë e kohës së ekzekutimit në projekt dhe instaloni mjetin komandë për gjenerimin e kodit:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Në direktorinë e paketës që kërkon kodim/dikodim, konfiguro `moon.pkg` (duke përdorur hapësirën e emrave të veçorive të mjeteve të jashtme të MoonBit `#icode.*`, pa asnjë paralajmërim nga kompilatori, pa pasur nevojë të çaktivizohet ndonjë paralajmërim):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Fillimi i shpejtë

Shëno strukturën ose enumerimin me `#icode._` (ose shëno veçmas me `#icode.encode` / `#icode.decode`):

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

Ekzekutoni `icode-gen` për të gjeneruar kodin e kodimit dhe dekodimit `*.icode.mbt` në të njëjtën direktori (në modalitetin e verifikimit CI përdorni `icode-gen --check`):

```bash
icode-gen
icode-gen --check
```

Serializoni ose deserializoni drejtpërdrejt në kodin e biznesit:

```moonbit
// Kodim dhe dekodim i drejtpërdrejtë
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Ripërdorni tamponin e daljes për të zvogëluar alokimin e memorisë
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Kufi i personalizuar i gjatësisë maksimale të dekodimit (mbrojtje nga hyrje malicioze të deformuara)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Përbërja e moduleve

- `anydb/icode/lib`: Koha e ekzekutimit bazë binare kolonare (`Encode`, `Decode`, `Out`, `IcodeError`, si dhe dekoduesit e kompresimit SIMD dhe skalarë)
- `anydb/icode/ast`: bibliotekë për analizën e sintaksës dhe gjenerimin e kodit me `#icode.*`, e bazuar në `moonbitlang/parser`
- `anydb/icode/icode-gen`: Mjet i pavarur i ekzekutueshëm për gjenerimin e kodit, `icode-gen`, i cili skanon kodin burim dhe gjeneron `*.icode.mbt`

## Vlerësimi i performancës

Duke përdorur katër grupet e benchmark-eve `log`, `mesh`, `minecraft_savedata` dhe `mk48`, bëhet krahasimi me `moonbitlang/protobuf` dhe `@json` zyrtare në Native (Apple M2 Max) dhe Wasm-GC (moonrun release):

- Në krahasim me `moonbitlang/protobuf`: prodhimi mesatar gjeometrik i serializimit në dy objektiva u rrit 16.5x (Native 31.0x, Wasm-GC 8.8x), prodhimi i deserializimit u rrit 10.8x (Native 8.9x, Wasm-GC 13.0x), madhësia fillestare u zvogëlua me 57.5%
- Në krahasim me `core/json`: prodhimi mesatar gjeometrik i serializimit në dy objektiva u rrit 23.6x (Native 33.1x, Wasm-GC 16.8x), prodhimi i deserializimit u rrit 28.8x (Native 26.7x, Wasm-GC 31.1x), madhësia fillestare u zvogëlua me 87.6%

![Krahasimi i prodhimit të serializimit dhe deserializimit të MoonBit (Native dhe Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Krahasimi i vëllimit të kodimit të MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
