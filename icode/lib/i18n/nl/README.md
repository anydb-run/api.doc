# icode/lib

Kernbibliotheek voor kolomgebaseerde binaire serialisatie en deserialisatie in MoonBit, gericht op zowel Native (LLVM) als Wasm-GC.

Velden van hetzelfde type worden per kolom gehergroepeerd en gecomprimeerd, wat zowel een compact formaat als een hoge doorvoer garandeert, en het little-endian-draadprotocol blijft compatibel met de Rust-versie van `icode`.

## Prestatietests

${ ./bench.md }

## Voorbeelden van installatie en gebruik

Installeer afhankelijkheden en de codegeneratietool:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Importeer de runtime in `moon.pkg` (`#icode.*` behoort tot de externe tool-attribuutnamespace van MoonBit, zonder compilerwaarschuwingen):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Voeg het `#icode._`-label toe aan een struct of enum, voer `icode-gen` uit om de `*.icode.mbt`-code voor codering en decodering te genereren, en roep deze vervolgens direct aan:

```moonbit
// Direct coderen en decoderen
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Outputbuffer hergebruiken om geheugentoewijzingen te beperken
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Aangepaste maximale decoderingslengte (bescherming tegen kwaadaardig misvormde invoer)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Kerninterfaces

- `encode`: serialiseert een waarde die `Encode` implementeert naar een deterministische little-endian-bytestream
- `encode_with_out`: serialiseert door de `Out`-buffer te hergebruiken
- `decode`: decodeert een waarde die `Decode` implementeert met de standaardlimiet; bij een fout wordt `IcodeError` gegooid
- `decode_with_limit`: decodeert met een aangepaste maximale kolomlengte
- `Out::new` / `Out::clear`: aanmaken en resetten van een herbruikbare coderingsbuffer
- `IcodeError`: enumeratie voor decoderingsfouten (waaronder buiten grenzen vallen, misvormde codering, mislukte UTF-8-validatie, dubbele sleutels, enz.)
