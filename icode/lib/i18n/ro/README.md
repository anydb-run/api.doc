# icode/lib

MoonBit este o bibliotecă de bază pentru serializarea și deserializarea binară pe coloane, destinată celor două ținte Native (LLVM) și Wasm-GC.

Câmpurile de același tip sunt reorganizate și comprimate pe coloane, echilibrând dimensiunea redusă cu debitul ridicat, și mențin compatibilitatea protocolului little-endian cu versiunea Rust a `icode`.

## Evaluarea performanței

${ ./bench.md }

## Exemple de instalare și utilizare

Instalarea dependențelor și a instrumentului de generare a codului:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

În `moon.pkg`, importați runtime-ul (`#icode.*` aparține spațiului de nume al atributelelor instrumentelor externe MoonBit, cu zero avertismente de la compilator):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Adăugați marcajul `#icode._` pe structuri sau enumerații, rulați `icode-gen` pentru a genera codul de codificare/decodificare `*.icode.mbt`, apoi chemați-l direct:

```moonbit
// Codificare și decodificare directă
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Reutilizați bufferul de ieșire pentru a reduce alocările de memorie
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Personalizați limita de lungime la decodificare (pentru a preveni intrările malițioase corupte)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Interfețe principale

- `encode`: serializează o valoare care implementează `Encode` într-un flux de biți determinist, little-endian
- `encode_with_out`: serializează reutilizând bufferul `Out`
- `decode`: decodifică o valoare care implementează `Decode` folosind limita implicită; în caz de eșec, aruncă `IcodeError`
- `decode_with_limit`: decodifică folosind o limită personalizată de lungime pe coloane
- `Out::new` / `Out::clear`: creează și, respectiv, resetează un buffer de codificare reutilizabil
- `IcodeError`: enumerație pentru erorile de decodificare (inclusiv depășirea limitei, codificare invalidă, eșecul verificării UTF-8, chei duplicate etc.)
