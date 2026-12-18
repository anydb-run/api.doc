# icode/lib

MoonBiti veerguline binaarse serialiseerimise ja deserialiseerimise põhiteek, mis on suunatud nii Native'ile (LLVM) kui ka Wasm-GC sihtmärgile.

Samatüüpi väljad grupeeritakse veergudeks ja komprimeeritakse, ühendades väikese mahu suure läbilaskevõimega ning säilitades Rusti versiooni `icode`-ga väikese lõppjärjestusega liini protokoli kooskõla.

## Tootluse hindamine

${ ./bench.md }

## Paigaldamise ja kasutamise näide

Paigaldage sõltuvused ja koodi genereerimise tööriist:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Impordige `moon.pkg`-is käitusaeg (`#icode.*` kuulub MoonBiti välise tööriista atribuutide nimeruumi, nulli kompilaatori hoiatust):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Lisage struktuurile või loendurile märgis `#icode._`, käivitage `icode-gen`, et genereerida `*.icode.mbt` kodeerimis- ja dekodeerimiskood, ning kutsuge seda otse:

```moonbit
// Otsene kodeerimine ja dekodeerimine
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Väljundpuhvri taaskasutamine mäluallokatsioonide vähendamiseks
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Kohandatud dekodeerimise pikkuse piirang (kahjulike moonutatud sisendite vältimiseks)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Põhiliidesed

- `encode`: serialiseerib `Encode`-i rakendava väärtuse deterministlikuks väikese lõppjärjestusega baitivoo
- `encode_with_out`: serialiseerib, taaskasutades `Out`-i puhvrit
- `decode`: dekodeerib `Decode`-i rakendava väärtuse vaikimisi piiranguga; vea korral viskab `IcodeError`
- `decode_with_limit`: dekodeerib kohandatud veeru pikkuse piiranguga
- `Out::new` / `Out::clear`: loob ja lähtestab taaskasutatava kodeerimispuhvri
- `IcodeError`: dekodeerimisvea enumeratsioon (hõlmab piirangust väljapääsu, kehtetut kodeeringut, UTF-8 kontrolli ebaõnnestumist, korduvaid võtmeid jne)
