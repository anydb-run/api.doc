# icode/lib

MoonBit és la biblioteca nuclear de serialització i deserialització binària per columnes, orientada als dos objectius Native (LLVM) i Wasm-GC.

Els camps del mateix tipus es reorganitzen i comprimeixen per columnes, combinant un volum reduït amb un rendiment elevat, i manté la coherència del protocol de fil little-endian amb la versió en Rust de `icode`.

## Avaluació del rendiment

${ ./bench.md }

## Exemples d'instal·lació i ús

Instal·leu les dependències i les eines de generació de codi:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Importeu el temps d'execució a `moon.pkg` (`#icode.*` pertany a l'espai de noms d'atributs d'eines externes de MoonBit, sense avisos del compilador):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Afegiu l'etiqueta `#icode._` a una estructura o enumeració, executeu `icode-gen` per generar el codi de codificació/descodificació `*.icode.mbt` i invoqueu-lo directament:

```moonbit
// Codificació i descodificació directes
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Reutilitzeu el búfer de sortida per reduir les assignacions de memòria
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Configureu un límit personalitzat per a la longitud de descodificació (per protegir contra entrades malicioses i malformades)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Interfícies principals

- `encode`: serialitza un valor que implementa `Encode` en un flux de bytes determinista little-endian
- `encode_with_out`: serialitza utilitzant un búfer `Out` reutilitzable
- `decode`: descodifica un valor que implementa `Decode` amb el límit per defecte; en cas d'error, llança `IcodeError`
- `decode_with_limit`: descodifica utilitzant un límit personalitzat per a la longitud de les columnes
- `Out::new` / `Out::clear`: creen i reinicialitzen un búfer de codificació reutilitzable
- `IcodeError`: enumeració d'errors de descodificació (inclosos desbordaments, codificació malformada, fallada de validació UTF-8, claus duplicades, etc.)
