# icode/lib

MoonBit estas kerna biblioteko por kolumna binara serialigo kaj deserialigo, celanta ambaŭ Nativan (LLVM) kaj Wasm-GC.

Kampoj de la sama tipo estas laŭkoluma reorganizitaj kaj kunpremitaj, kombineante malgrandan volumenon kun alta trafluo, kaj konservante kongruon kun la malgrandendanta kabla protokolo de la Rust-versio de `icode`.

## Rendimentaj testoj

${ ./bench.md }

## Ekzemploj de instalado kaj uzado

Instalu dependaĵojn kaj kodoĝenerajn ilojn:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

En `moon.pkg` importu la rultempon (`#icode.*` apartenas al la nomspaco de la apartaĵoj de eksteraj iloj de MoonBit, sen ajna kompilaverto):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Aldonu la markon `#icode._` al strukturo aŭ enumeracio, rulu `icode-gen` por generi la kodon por kodado kaj malkodado en `*.icode.mbt`, kaj poste rekte ĝin alvoku:

```moonbit
// Rekta kodado kaj malkodado
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Reuzu la eligan buferon por redukti memorallokadon
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Agordu propran limon por la malkodada longo (por preventi malicajn misformitajn enigaĵojn)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Ĉefaj interfaĉoj

- `encode`: serialigas valoron, kiu efektivigas `Encode`, al determinisma malgrandendanta bajtofluo
- `encode_with_out`: serialigas per reuzata bufero `Out`
- `decode`: malkodas valoron, kiu efektivigas `Decode`, uzante la defaŭltan limon; ĉe fiasko ĝi ĵetas `IcodeError`
- `decode_with_limit`: malkodas uzante propran limon por la kolumna longo
- `Out::new` / `Out::clear`: kreas kaj resetas reuzeblan kodan buferon
- `IcodeError`: enumeracio de malkodaj eraroj (inkluzive de transpaŝo de limo, misforma kodado, malsukceso de UTF-8-kontrolo, duobla ŝlosilo ktp.)
