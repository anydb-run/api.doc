# anydb/icode

Bibliotek for kolonnebasert binær serialisering og deserialisering i MoonBit med mål for både Native (LLVM) og Wasm-GC, som er bytevis interoperabelt med Rust-versjonen av `icode` og JS-versjonen `@i18n.site/icode` ved hjelp av same little-endian-protokoll.

Felt av same type blir omorganiserte i kolonnar, med bitkomprimering, PFOR-feilretting, ordbokbasert segmentering av strengar og v128 SIMD-/skalærkanalar, for å balansere høg gjennomstrøyming og lite kodingsvolum.

## Installasjon og konfigurasjon

Legg til køyretidsavhengnader i prosjektet og installer kommandolinjeverktøyet for kodegenerering:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Konfigurer `moon.pkg` i katalogen for pakkar som skal koderast og dekodast (ved å bruke attributtnamnerommet `#icode.*` for eksterne MoonBit-verktøy; null åtvaringar frå kompilatoren, og ein treng ikkje å slå av nokon åtvaringar):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Kom i gang raskt

Merk strukturar eller enumerasjonar med `#icode._` (eller merk dei enkeltvis med `#icode.encode` / `#icode.decode`):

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

Kjør `icode-gen` for å generere kodekterings- og -dekodingskoden `*.icode.mbt` i same katalog (bruk `icode-gen --check` i CI-verifiseringsmodus):

```bash
icode-gen
icode-gen --check
```

Serialiser eller deserialiser direkte i forretningskoden:

```moonbit
// Direkte kodektering og -dekoding
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Gjenbruk utdatabufferten for å redusere minnetildeling
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Tilpassa øvre grense for deserialiseringslengd (for å verne mot skadelege, feilforma inndata)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Moduloppbygging

- `anydb/icode/lib`: Kjernekøyrerommet for kolonnebasert binærbehandling (`Encode`, `Decode`, `Out`, `IcodeError` og SIMD- og skalærkomprimeringsdekodarar)
- `anydb/icode/ast`: Bibliotek for syntaksanalyse og kodegenerering av `#icode.*` basert på `moonbitlang/parser`
- `anydb/icode/icode-gen`: Sjølvstendig, køyrbart kodegenereringsverktøy `icode-gen` som skannar kjeldekoden og genererer `*.icode.mbt`

## Ytingstesting

Samanliknar den offisielle `moonbitlang/protobuf` og `@json` ved bruk av fire benchmarksett – `log`, `mesh`, `minecraft_savedata` og `mk48` – på Native (Apple M2 Max) og Wasm-GC (moonrun release):

- Samanlikna med `moonbitlang/protobuf`: Geometrisk gjennomsnittleg auke i serialiseringst gjennomstrøyming for begge målplattformar: 16,5 gonger (Native 31,0 gonger, Wasm-GC 8,8 gonger), auke i deserialisering: 10,8 gonger (Native 8,9 gonger, Wasm-GC 13,0 gonger), opphavleg storleik redusert med 57,5 %
- Samanlikna med `core/json`: Geometrisk gjennomsnittleg auke i serialiseringst gjennomstrøyming for begge målplattformar: 23,6 gonger (Native 33,1 gonger, Wasm-GC 16,8 gonger), auke i deserialisering: 28,8 gonger (Native 26,7 gonger, Wasm-GC 31,1 gonger), opphavleg storleik redusert med 87,6 %

![Samanlikning av serialiserings- og deserialiseringsgjennomstrøyming i MoonBit (Native og Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Samanlikning av kodingsvolum i MoonBit (icode, moonbitlang/protobuf og JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
