# icode/lib

MoonBitova jedrna knjižnica za stolpčno binarno serializacijo in deserializacijo, usmerjena v dvojni cilji Native (LLVM) in Wasm-GC.

Polja iste vrste se reorganizirajo in stisnejo po stolpcih, kar omogoča tako majhno velikost kot visoko prepustnost, hkrati pa ohranja združljivost maloendijanskega linijskega protokola z Rustovo različico `icode`.

## Meritve zmogljivosti

${ ./bench.md }

## Primeri namestitve in uporabe

Namestitev odvisnosti in orodij za generiranje kode：

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

V `moon.pkg` uvozite runtime（`#icode.*` pripada zunanjemu orodnemu prostoru imen MoonBit, brez opozoril kompilatorja）：

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Na strukturo ali enumeracijo dodajte oznako `#icode._`, zaženite `icode-gen` za generiranje kode za kodiranje in dekodiranje `*.icode.mbt` ter jo neposredno pokličite：

```moonbit
// Neposredno kodiranje in dekodiranje
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Ponovna uporaba izhodnega medpomnilnika zmanjša alokacije pomnilnika
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Lastna zgornja meja dolžine dekodiranja (za zaščito pred zlonamernimi nepravilnimi vhodi)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Ključni vmesniki

- `encode`: vrednost, ki implementira `Encode`, serializira v determinističen maloendijanski pretok bajtov
- `encode_with_out`: serializira z ponovno uporabo medpomnilnika `Out`
- `decode`: dekodira vrednost, ki implementira `Decode`, z privzeto zgornjo mejo; ob neuspehu vrže `IcodeError`
- `decode_with_limit`: dekodira z lastno zgornjo mejo dolžine stolpca
- `Out::new` / `Out::clear`: ustvari oziroma ponastavi medpomnilnik za ponovno uporabo pri kodiranju
- `IcodeError`: enumeracija napak dekodiranja (med drugim prekoračitev meje, nepravilna koda, neuspešno preverjanje UTF-8 in podvojene ključe)
