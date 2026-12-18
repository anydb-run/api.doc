# anydb/icode

Pirtûkxaneya MoonBit a rêzkirî ya binarî ji bo serialîzekirin û deserialîzekirinê, ku ji bo her du armancên Native (LLVM) û Wasm-GC hatiye çêkirin û bi guhertoya Rustê ya `icode` û guhertoya JSê ya `@i18n.site/icode` re di asta protokola xêzikî ya biçûk-endian de biyt bi byt hevkar e.

Qadên heman cureyê li gorî stûnan ji nû ve tên rêzkirin; bi kompresyona bitan, sererastkirina derbeyên PFOR, ferhengê parçebûyî ya rêzikan û kanala v128 SIMD / skaler, hem derbasdariya bilind hem jî qebareya biçûk a kodkirinê peyda dike.

## Sazkirin û mîhengkirin

Di projeyê de girêdayîbûnên dema xebitandinê zêde bikin û amûra rêza fermanê ya hilberîna kodê saz bikin:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Di peldanka pakêtên ku hewceyê kodkirin û kodvekirinê ne, `moon.pkg` veqetînin (bi navnîşana taybetmendiyên amûrên derveyî yên MoonBit `#icode.*`; kompîlator sifir hişyarî dide, ne hewce ye tu hişyarî were girtin):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Destpêka bilez

Li ser struktûr an jî enumerasyonê `#icode._` nîşan bikin (an jî tenê `#icode.encode` / `#icode.decode` nîşan bikin):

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

`icode-gen` bixebitînin da ku di heman peldankê de koda kodkirin û vekolînê ya `*.icode.mbt` hilberînin (di moda piştrastkirina CI de `icode-gen --check` bi kar bînin):

```bash
icode-gen
icode-gen --check
```

Di koda karî de rasterast serialîze an deserialîze bikin:

```moonbit
// Kodkirin û vekolîna rasterast
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Bikaranîna dubare ya tampona derketinê ji bo kêmkirina veqetandina bîranînê
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Sînorê taybet ê dirêjahiya vekolînê (ji bo parastinê li hember têketinên xerab û neasayî)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Pêkhateya modulê

- `anydb/icode/lib`: Bingeha dema xebitandinê ya binarî ya rêzkirî (`Encode`, `Decode`, `Out`, `IcodeError`, vekolerên kompresyonê yên SIMD û skaler)
- `anydb/icode/ast`: pirtûkxaneya şîrovekirina gramerê û hilberandina kodê ya `#icode.*` li ser bingeha `moonbitlang/parser`
- `anydb/icode/icode-gen`: Amûra serbixwe ya pêkanînê ya hilberîna kodê `icode-gen`, ku koda çavkanî dişopîne û `*.icode.mbt` hilberîne

## Nirxandina performansê

Li ser bingeha çar komên pîvanan ên `log`, `mesh`, `minecraft_savedata`, `mk48`, di Native (Apple M2 Max) û Wasm-GC (moonrun release) de bi `moonbitlang/protobuf` û `@json` ên fermî re tê berawirdkirin:

- Li gorî `moonbitlang/protobuf`: navgîniya geometrîk a leza serialîzasyonê ya du-aramanc zêde bûye 16.5x (Native 31.0x, Wasm-GC 8.8x), leza deserialîzasyonê zêde bûye 10.8x (Native 8.9x, Wasm-GC 13.0x), mezinahiya bingehîn kêm bûye 57.5%
- Li gorî `core/json`: navgîniya geometrîk a leza serialîzasyonê ya du-aramanc zêde bûye 23.6x (Native 33.1x, Wasm-GC 16.8x), leza deserialîzasyonê zêde bûye 28.8x (Native 26.7x, Wasm-GC 31.1x), mezinahiya bingehîn kêm bûye 87.6%

![Berawirdkirina leza serialîzasyon û deserialîzasyonê ya MoonBit (Native û Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Berawirdkirina qebareya kodkirinê ya MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
