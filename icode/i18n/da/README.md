# anydb/icode

MoonBit-bibliotek til kolonnebaseret binær serialisering og deserialisering med målrettelse til både Native (LLVM) og Wasm-GC, byte-for-byte interoperabel med Rust-versionen af `icode` og JS-versionen af `@i18n.site/icode` i lille-endian-trådsprotokol.

Felter af samme type omgrupperes i kolonner, kombineret med bitkomprimering, PFOR-fejlretning, ordbaseret opdeling af strenge samt v128 SIMD-/skalarkanaler, hvilket sikrer både høj throughput og lille kodningsstørrelse.

## Installation og konfiguration

Føj runtime-afhængigheder til projektet og installer kommandolinjeværktøjet til kodegenerering:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Konfigurer `moon.pkg` i det pakkekatalog, hvor der skal kodes og afkodes (ved at bruge MoonBits eksterne værktøjsattributnavnerum `#icode.*`; kompilatoren giver nul advarsler, og der er ikke behov for at deaktivere nogen advarsler):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Hurtig start

Annotér strukturer eller enum'er med `#icode._` (eller anfør separat med `#icode.encode` / `#icode.decode`):

```moonbit
#icode._
pub enum Kind {
  Sensor
  Gateway
}

#icode._
pub struct Metric {
  id : UInt
  kind : Kind
  label : String
  value : Float
}
```

Kør `icode-gen` for at generere kodnings- og afkodningskoden `*.icode.mbt` i samme katalog (brug `icode-gen --check` i CI-valideringstilstand):

```bash
icode-gen
icode-gen --check
```

Serialiser eller deserialiser direkte i forretningskoden:

```moonbit
// Direkte kodning og afkodning
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Genbrug outputbufferen for at reducere hukommelsestildeling
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Brugerdefineret øvre grænse for afkodningslængde (beskyttelse mod ondsindet deform input)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Modulopbygning

- `anydb/icode/lib`: Kerne-runtime til kolonnebaseret binær serialisering (`Encode`, `Decode`, `Out`, `IcodeError` samt SIMD- og skalarkomprimeringsafkodere)
- `anydb/icode/ast`: et bibliotek til `#icode.*`-syntaksanalyse og kodegenerering baseret på `moonbitlang/parser`
- `anydb/icode/icode-gen`: Selvstændigt eksekverbart kodegenereringsværktøj `icode-gen`, der scanner kildekode og genererer `*.icode.mbt`

## Ydeevneevaluering

Basert på benchmarkgrupperne `log`, `mesh`, `minecraft_savedata` og `mk48`, sammenlignet med officielle `moonbitlang/protobuf` og `@json` på Native (Apple M2 Max) og Wasm-GC (moonrun release):

- Sammenlignet med `moonbitlang/protobuf`: den geometriske gennemsnitlige throughput for serialisering på de to mål er steget med 16.5x (Native 31.0x, Wasm-GC 8.8x), afserialisering er steget med 10.8x (Native 8.9x, Wasm-GC 13.0x), og den oprindelige størrelse er reduceret med 57.5%
- Sammenlignet med `core/json`: den geometriske gennemsnitlige throughput for serialisering på de to mål er steget med 23.6x (Native 33.1x, Wasm-GC 16.8x), afserialisering er steget med 28.8x (Native 26.7x, Wasm-GC 31.1x), og den oprindelige størrelse er reduceret med 87.6%

![Sammenligning af serialiserings- og afserialiseringsthroughput i MoonBit (Native og Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Kodningsstørrelse-sammenligning for MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
