# icode/lib

Kernebibliotek til kolonnebaseret binær serialisering og deserialisering i MoonBit, målrettet både Native (LLVM) og Wasm-GC.

Felter af samme type genorganiseres og komprimeres i kolonner, hvilket kombinerer lille størrelse med høj gennemstrømning, samtidig med at little-endian-trådsprotokollen er i overensstemmelse med Rust-versionen af `icode`.

## Ydeevneevaluering

${ ./bench.md }

## Eksempel på installation og brug

Installer afhængigheder og kodegenereringsværktøjer:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Importér runtime i `moon.pkg` (`#icode.*` tilhører navnerummet for MoonBits eksterne værktøjsattributter, nul kompileringsadvarsler):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Tilføj markeringen `#icode._` til en struktur eller enum, kør `icode-gen` for at generere `*.icode.mbt`-kode til kodning/afkodning, og kald den derefter direkte:

```moonbit
// Direkte kodning og afkodning
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Genbrug outputbufferen for at reducere hukommelsestildeling
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Brugerdefineret øvre grænse for afkodningslængde (for at forhindre ondsindet, fejldannet input)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Kernegrænseflader

- `encode`: Serialiserer en værdi, der implementerer `Encode`, til en deterministisk little-endian-bytestrøm
- `encode_with_out`: Genbruger `Out`-bufferen til serialisering
- `decode`: Afkoder en værdi, der implementerer `Decode`, med standardgrænsen; ved fejl kastes `IcodeError`
- `decode_with_limit`: Afkoder med en brugerdefineret øvre grænse for kolonnelængden
- `Out::new` / `Out::clear`: Opretter og nulstiller en genbrugelig kodningsbuffer
- `IcodeError`: Enum for afkodningsfejl (herunder grænseoverskridelse, fejldannet kodning, mislykket UTF-8-validering, dublerede nøgler osv.)
