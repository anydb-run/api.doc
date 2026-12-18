# icode/lib

A MoonBit oszlopalapú bináris sorozatosítási és visszaalakítási magkönyvtára natív (LLVM) és Wasm-GC célpontokra.

Az azonos típusú mezőket oszlopokba rendezve tömöríti, így egyszerre kínál kis méretet és nagy áteresztőképességet, miközben a Rust-verziós `icode` kis végű sorrendű vonalbeli protokolljával is kompatibilis.

## Teljesítményértékelés

${ ./bench.md }

## Telepítési és használati példák

Függőségek és kódgeneráló eszköz telepítése:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Importálja a futásidejét a `moon.pkg` fájlban (`#icode.*` a MoonBit külső eszközeinek tulajdonságnevesítési névtéréhez tartozik, a kompilátor nem ad figyelmeztetést):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Adja hozzá a `#icode._` jelölést egy struktúrához vagy enumhoz, futtassa az `icode-gen` parancsot az `*.icode.mbt` kódolási és dekódolási kódok létrehozásához, majd közvetlenül hívja:

```moonbit
// Közvetlen kódolás és visszaalakítás
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// A kimeneti puffer újrahasználatával csökkenthető a memóriaallokáció
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Egyéni visszaalakítási hosszhatár (rosszindulatú, torzított bemenetek ellen)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Alapfelületek

- `encode`: a `Encode` interfészt megvalósító értéket determinisztikus, kis végű sorrendű bájtfolyammá sorozatosítja
- `encode_with_out`: a `Out` puffer újrahasználatával hajtja végre a sorozatosítást
- `decode`: az alapértelmezett hosszhatárt használva visszaalakítja a `Decode` interfészt megvalósító értéket; hiba esetén `IcodeError` hibát dob
- `decode_with_limit`: egyéni oszlophossz-határt használva hajtja végre a visszaalakítást
- `Out::new` / `Out::clear`: létrehoz, illetve visszaállít egy újrahasználatra alkalmas kódolási puffert
- `IcodeError`: visszaalakítási hiba enumerációja (tartalmazza a határlépést, a hibás kódolást, a UTF-8-ellenőrzés kudarcát, az ismételt kulcsokat stb.)
