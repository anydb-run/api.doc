# icode/lib

MoonBit – kjernelbibliotek for kolonnebasert binær serialisering og deserialisering, retta mot både Native (LLVM) og Wasm-GC.

Felt av same type blir omorganiserte og komprimerte etter kolonne, noko som balanserer liten storleik med høg gjennomstrøyming, og protokollen er i samsvar med little-endian-nettprotokollen til Rust-versjonen av `icode`.

## Prestasjonstesting

${ ./bench.md }

## Døme på installasjon og bruk

Installer avhengigheiter og kodegenereringsverktøy:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Importer køyretida i `moon.pkg` (`#icode.*` høyrer til namnerommet for eksterne verktøgeigenskapar i MoonBit, noll kompilervarsel):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Legg til merket `#icode._` på ein struct eller ein enum, køyr `icode-gen` for å generere `*.icode.mbt`-kode for koding og dekoding, og kall det direkte deretter:

```moonbit
// Direkte koding og dekoding
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Gjenbruk utdatabufferten for å redusere minnetildeling
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Tilpassa øvre grense for dekodingslengd (for å verne mot skadelege, feilforma inndata)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Kjernegrensesnitt

- `encode`: serialiserer ein verdi som implementerer `Encode` til ein deterministisk little-endian-byteflyt
- `encode_with_out`: serialiserer ved å gjenbruke `Out`-bufferten
- `decode`: dekodar ein verdi som implementerer `Decode` med standardgrensa, og kastar `IcodeError` ved feil
- `decode_with_limit`: dekodar med ein tilpassa øvre grense for kolonnelengda
- `Out::new` / `Out::clear`: opprettar og nullstiller ein gjenbrukbar kodingbuffert
- `IcodeError`: enum for dekodingsfeil (blant anna grenseoverskriding, feilforma koding, mislykka UTF-8-validering og dupliserte nøklar)
