# icode/lib

MoonBit është biblioteka bazë për serializimin dhe deserializimin binar në shtylla, e synuar për dy objektiva: Native (LLVM) dhe Wasm-GC.

Fushat e të njëjtit lloj riorganizohen dhe kompresohen sipas shtyllave, duke balancuar madhësinë e vogël me prodhimtarinë e lartë, ndërsa ruhet përputhshmëria me protokollin e rendit little-endian të `icode`-s në Rust.

## Vlerësimi i performancës

${ ./bench.md }

## Shembuj të instalimit dhe përdorimit

Instaloni varësitë dhe mjetin e gjenerimit të kodit:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Në `moon.pkg` importoni runtime-in (`#icode.*` i përket hapësirës së emërtimit të veçorive të mjeteve të jashtme të MoonBit-it, pa paralajmërime nga kompilatori):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Shteni shenjën `#icode._` në struktura ose enumerime, ekzekutoni `icode-gen` për të gjeneruar kodin e kodimit/dekodimit `*.icode.mbt` dhe thirrni atë drejtpërdrejt:

```moonbit
// Kodim dhe deshkodim i drejtpërdrejtë
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Ripërdorimi i tamponit të daljes për të zvogëluar alokimin e memorisë
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Kufizimi i personalizuar i gjatësisë së deshkodimit (për parandalimin e hyrjeve malicioze të deformuara)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Ndërfaqet bazë

- `encode`: Serializon vlerat që zbatojnë `Encode` në një rrjedhë bytej deterministe me rend little-endian
- `encode_with_out`: Ripërdor tamponin `Out` për serializim
- `decode`: Deserializon vlerat që zbatojnë `Decode` duke përdorur kufirin parazgjedhor; në rast dështimi hidh `IcodeError`
- `decode_with_limit`: Deserializon duke përdorur një kufi të personalizuar për gjatësinë e shtyllave
- `Out::new` / `Out::clear`: Krijon dhe rishet tamponin e kodimit që mund të ripërdoret
- `IcodeError`: Enumerim i gabimeve të deshkodimit (përfshirë daljen jashtë kufijve, kodimin e deformuar, dështimin e verifikimit UTF-8, çelësat e dyfishtë etj.)
