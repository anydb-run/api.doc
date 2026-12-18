# icode/lib

Pirtûkxaneya bingehîn a rêzkirin û vegerandina binarî ya stûnî ji bo MoonBit, ku ji bo du armancên Native (LLVM) û Wasm-GC hatiye çêkirin.

Qadên heman cureyê li gorî stûnan tên rêxistin û kompreskirin; hem qebareya biçûk û hem jî leza bilind a veguhastinê diparêze, û bi guhertoya Rustê ya `icode` re li gorî protokola rêza little-endian li hev tê.

## Nirxandina performansê

${ ./bench.md }

## Mînakên sazkirin û bikaranînê

Girêdayîbûn û amûrên hilberandina kodê saz bike:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Di `moon.pkg` de runtime import bike (`#icode.*` beşa navbera taybetmendiyên amûrên derveyî yên MoonBit e, bêyî tu hişyarîya kompîleyerê):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Li ser struktur an jî enum nîşana `#icode._` zêde bike, `icode-gen` bimeşîne da ku koda codec a `*.icode.mbt` hilberîne, paşê rasterast wê bixwe:

```moonbit
// Kodkirin û vekodkirina rasterast
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Kêmkirina veqetandina bîranînê bi ji nû ve bikaranîna tampona derketinê
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Sînorê taybet ê dirêjahiya vekodandinê (ji bo parastina li hember têketinên xirabkar ên neasayî)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Navendên bingehîn

- `encode`: Nirxek ku `Encode` pêk tîne, wekî herikîna byte-ên diyarkirî ya little-endian rêz dike
- `encode_with_out`: Ji bo rêzkirinê tampona `Out` ji nû ve bi kar tîne
- `decode`: Bi sînorê standardê nirxek ku `Decode` pêk tîne vedikole; di serkeftî nebûnê de `IcodeError` derdixe
- `decode_with_limit`: Bi sînorê taybet ê dirêjahiya stûnan vevedikole
- `Out::new` / `Out::clear`: Tampona kodkirinê ya ji nû ve bikaranînê diafirînin û paqij dikin
- `IcodeError`: Enumerasyona xeletiyên vekodandinê (di nav de derbasbûna sînorê, kodkirina neasayî, têkçûna piştrastkirina UTF-8, kilîdên dubare û hwd.)
