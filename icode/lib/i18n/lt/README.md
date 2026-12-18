# icode/lib

„MoonBit" stulpelinės binarinės serializacijos ir deserializacijos pagrindinė biblioteka, skirta dviem taikiniams – „Native" (LLVM) ir „Wasm-GC".

Vienodo tipo laukai grupuojami ir suspaudžiami pagal stulpelius, derinant kompaktiškumą su dideliu pralaidumiu; išlaikomas mažojo galo tvarkos laido protokolo atitikimas su Rust versijos `icode`.

## Našumo vertinimas

${ ./bench.md }

## Diegimo ir naudojimo pavyzdys

Priklausomybių ir kodo generavimo įrankio diegimas:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

`moon.pkg` importuokite paleidimo aplinką (`#icode.*` priklauso išorinių MoonBit įrankių atributų erdvei – nulis kompiliatoriaus įspėjimų):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Prie struktūros arba perėjimo pridėkite `#icode._` žymą, paleiskite `icode-gen`, kad sugeneruotumėte `*.icode.mbt` kodavimo ir dekodavimo kodą, o paskui jį tiesiogiai iškvieskite:

```moonbit
// Tiesioginis kodavimas ir dekodavimas
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Pakartotinis išvesties buferio naudojimas mažina atminties skirstymą
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Savavališkas dekodavimo ilgio limitas (apsauga nuo kenksmingų iškraipytų duomenų)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Pagrindinės sąsajos

- `encode`: serializuoja `Encode` įgyvendinančią vertę į deterministinį mažojo galo tvarkos baitų srautą
- `encode_with_out`: pakartotinai naudoja `Out` buferį serializacijai
- `decode`: dekoduoja `Decode` įgyvendinančią vertę, naudodama numatytąjį limitą; gedimo atveju išmeta `IcodeError`
- `decode_with_limit`: dekoduoja, naudodama savavališką stulpelio ilgio limitą
- `Out::new` / `Out::clear`: sukuria ir išvalo pakartotinai naudojamą kodavimo buferį
- `IcodeError`: dekodavimo klaidų enum (įskaitant ribų viršijimą, netinkamą kodavimą, UTF-8 patikrinimo nesėkmę, pasikartojančius raktus ir kt.)
