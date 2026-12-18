# anydb/icode

Een MoonBit-bibliotheek voor kolomsgeoriënteerde binaire serialisatie en deserialisatie, gericht op zowel Native (LLVM) als Wasm-GC, met bytevoorbyte draadprotocol-compatibiliteit (little-endian) met de Rust-versie `icode` en de JS-versie `@i18n.site/icode`.

Velden van hetzelfde type worden per kolom hergroepeerd, in combinatie met bitcompressie, PFOR-uitleggingen, segmenteerde stringdictionary en v128 SIMD/scalar lanes, voor een goede balans tussen hoge doorvoer en kleine codergrootte.

## Installeren en configureren

Voeg de runtime-afhankelijkheid toe aan het project en installeer het codegeneratiecommandotool:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Configureer `moon.pkg` in de pakketmap waar codering en decodering nodig zijn (met de naamruimte `#icode.*` voor attributen van externe MoonBit-tools; de compiler geeft geen waarschuwingen en er hoeven geen waarschuwingen te worden uitgeschakeld):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Snelstart

Annoteer een struct of enum met `#icode._` (of gebruik afzonderlijk `#icode.encode` / `#icode.decode`):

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

Voer `icode-gen` uit om de coderings- en decoderscode `*.icode.mbt` in dezelfde map te genereren (gebruik `icode-gen --check` in de CI-validatiemodus):

```bash
icode-gen
icode-gen --check
```

Serialiseer of deserialiseer direct in de businesscode:

```moonbit
// Direct coderen en decoderen
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Hergebruik van de outputbuffer om geheugentoewijzingen te verminderen
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Aangepaste maximale decoderlengte (ter bescherming tegen kwaadaardige vervalste invoer)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Moduleopbouw

- `anydb/icode/lib`: kernkolomsgeoriënteerde binaire runtime (`Encode`, `Decode`, `Out`, `IcodeError`, SIMD- en scalar compressiedecoders)
- `anydb/icode/ast`: bibliotheek voor het parseren van `#icode.*`-syntaxis en het genereren van code op basis van `moonbitlang/parser`
- `anydb/icode/icode-gen`: standalone codegeneratie-executable `icode-gen`, scant de broncode en genereert `*.icode.mbt`

## Prestatietests

Op basis van de vier benchmarksets `log`, `mesh`, `minecraft_savedata` en `mk48`, onder Native (Apple M2 Max) en Wasm-GC (moonrun release) vergeleken met officiële `moonbitlang/protobuf` en `@json`:

- Ten opzichte van `moonbitlang/protobuf`: 16.5x hogere geometrisch gemiddelde serialisatiedoorvoer voor beide doelplatformen (Native 31.0x, Wasm-GC 8.8x), 10.8x hogere deserialisatiedoorvoer (Native 8.9x, Wasm-GC 13.0x) en 57.5% kleinere oorspronkelijke omvang
- Ten opzichte van `core/json`: 23.6x hogere geometrisch gemiddelde serialisatiedoorvoer voor beide doelplatformen (Native 33.1x, Wasm-GC 16.8x), 28.8x hogere deserialisatiedoorvoer (Native 26.7x, Wasm-GC 31.1x) en 87.6% kleinere oorspronkelijke omvang

![Vergelijking van de serialisatie- en deserialisatiedoorvoer van MoonBit (Native en Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Vergelijking van codergrootte in MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
