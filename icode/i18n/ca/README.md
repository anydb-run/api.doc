# anydb/icode

Biblioteca de serialització i deserialització binària en columnes de MoonBit, orientada als dos objectius Native (LLVM) i Wasm-GC, que manté interoperabilitat byte a byte del protocol de seqüència little-endian amb la versió en Rust de `icode` i la versió en JS de `@i18n.site/icode`.

Els camps del mateix tipus es reorganitzen per columnes, combinant compressió a nivell de bit, reparació d'anomalies amb PFOR, diccionaris segmentats per cadenes i canals v128 SIMD / escalar, per aconseguir un alt rendiment amb un volum d'encodatge reduït.

## Instal·lació i configuració

Afegiu les dependències d'execució al projecte i instal·leu l'eina de línia d'ordres per generar codi:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Configureu `moon.pkg` al directori del paquet on cal fer codificació i descodificació (utilitzant l'espai de noms d'atributs d'eines externes de MoonBit `#icode.*`; el compilador no emet cap advertència i no cal desactivar-ne cap):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Primeres passes

Afegiu l'etiqueta `#icode._` a una estructura o una enumeració (o bé `#icode.encode` / `#icode.decode` per separat):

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

Executeu `icode-gen` per generar el codi de codificació i descodificació `*.icode.mbt` al mateix directori (per al mode de verificació de CI, feu servir `icode-gen --check`):

```bash
icode-gen
icode-gen --check
```

Serialitzeu o deserialitzeu directament des del codi d'aplicació:

```moonbit
// Codificació i descodificació directes
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Reutilitzeu el búfer de sortida per reduir les assignacions de memòria
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Configureu un límit personalitzat per a la longitud de descodificació (per protegir contra entrades malicioses i malformades)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Composició dels mòduls

- `anydb/icode/lib`: temps d'execució binari en columnes principal (`Encode`, `Decode`, `Out`, `IcodeError` i descomprimidors SIMD i escalars)
- `anydb/icode/ast`: biblioteca d'anàlisi de la sintaxi `#icode.*` i generació de codi basada en `moonbitlang/parser`
- `anydb/icode/icode-gen`: eina autònoma executable de generació de codi `icode-gen` que escaneja el codi font i genera `*.icode.mbt`

## Avaluació del rendiment

A partir de quatre conjunts de proves de referència — `log`, `mesh`, `minecraft_savedata` i `mk48` —, es comparen `moonbitlang/protobuf` i `@json` oficials en els objectius Native (Apple M2 Max) i Wasm-GC (moonrun release):

- En comparació amb `moonbitlang/protobuf`: el rendiment mitjà geomètric de la serialització en les dues plataformes augmenta 16,5 vegades (31,0x en Native i 8,8x en Wasm-GC), la deserialització augmenta 10,8 vegades (8,9x en Native i 13,0x en Wasm-GC) i el volum original es redueix un 57,5%
- En comparació amb `core/json`: el rendiment mitjà geomètric de la serialització en les dues plataformes augmenta 23,6 vegades (33,1x en Native i 16,8x en Wasm-GC), la deserialització augmenta 28,8 vegades (26,7x en Native i 31,1x en Wasm-GC) i el volum original es redueix un 87,6%

![Comparativa del rendiment de serialització i deserialització de MoonBit (Native i Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Comparativa del volum d'encodatge de MoonBit (icode, moonbitlang/protobuf i JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
