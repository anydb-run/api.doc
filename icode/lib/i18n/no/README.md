# icode/lib

MoonBit er et kjernebibliotek for kolonnebasert binær serialisering og deserialisering, rettet mot både Native (LLVM) og Wasm-GC.

Felt av samme type grupperes og komprimeres i kolonner, noe som balanserer lav lagringsbruk med høy gjennomstrømning, og protokollen er kompatibel med little-endian-varianten av Rust-versjonen av `icode`.

## Ytelsesmålinger

${ ./bench.md }

## Eksempel på installasjon og bruk

Installer avhengigheter og verktøy for kodegenerering:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Importer kjøreiden i `moon.pkg` (`#icode.*` tilhører MoonBits navnerom for eksterne verktøyegenskaper, ingen kompilervarsler):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Legg til merket `#icode._` på en struktur eller enum, kjør `icode-gen` for å generere `*.icode.mbt`-kode for koding og dekoding, og kall den deretter direkte:

```moonbit
// Direkte koding og dekoding
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Gjenbruk utdatabufferen for å redusere minnetildeling
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Tilpasset øvre grense for dekoding (for å beskytte mot ondsinnede, feilformede inndata)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Kjernegrensesnitt

- `encode`: Serialiserer en verdi som implementerer `Encode` til en deterministisk little-endian-byteflyt.
- `encode_with_out`: Serialiserer ved å gjenbruke `Out`-bufferen.
- `decode`: Dekoderer en verdi som implementerer `Decode` med standardgrensen; ved feil kastes `IcodeError`.
- `decode_with_limit`: Dekoderer med en tilpasset øvre grense for kolonnelengde.
- `Out::new` / `Out::clear`: Oppretter og tilbakestiller en gjenbrukbar kodebuffer.
- `IcodeError`: Enum for dekodingsfeil (inkludert grenseoverskridelse, feilformet koding, feil UTF-8-validering, dupliserte nøkler og mer).
