# icode/lib

MoonBit se kernbiblioteek vir kolomgebaseerde binêre serialisering en deserialisering, gemik op die dubbele teikens Native (LLVM) en Wasm-GC.

Veld van dieselfde tipe word kolomgebaseer hergroepeer en saamgepers, wat 'n klein omvang as hoë deputs handhaaf, en bly versoenbaar met die klein-einde-orde-lynprotokol van die Rust-weergawe van `icode`.

## Prestasie-evaluering

${ ./bench.md }

## Voorbeeld van installasie en gebruik

Installeer afhanklikhede en die kodegenereringstool:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Voer die runtime in `moon.pkg` in (`#icode.*` behoort tot MoonBit se eksterne tool-eienskapsname-ruimte, met nul kompileringwaarskuwings):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Voeg die `#icode._`-merk by 'n struktuur of enumerasie, voer `icode-gen` uit om `*.icode.mbt`-kode vir enkodering en dekodering te genereer, en roep dit daarna direk aan:

```moonbit
// Direkte enkodering en ontkodering
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Hergebruik die uitvoerbuffer om geheue-toewysing te verminder
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Pas die maksimum ontkoderingslengte aan (om kwaadwillig vervormde invoer te voorkom)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Kernkoppelvlakke

- `encode`: Serialiseer 'n waarde wat `Encode` implementeer na 'n deterministiese klein-einde-orde grepestroom
- `encode_with_out`: Serialiseer deur die `Out`-buffer te hergebruik
- `decode`: Ontkoder 'n waarde wat `Decode` implementeer met die versteklimiet; gooi `IcodeError` indien dit misluk
- `decode_with_limit`: Ontkoder met 'n pasgemaakte maksimum kolomlengte
- `Out::new` / `Out::clear`: Skep en herstel 'n herbruikbare enkoderingsbuffer
- `IcodeError`: Enumerasie vir ontkoderingsfoute (insluitend buitensgrense, vervormde enkodering, mislukte UTF-8-validering, dubbele sleutels, ens.)
