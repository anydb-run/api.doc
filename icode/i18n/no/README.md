# anydb/icode

MoonBit-bibliotek for kolonnebasert binær serialisering og deserialisering rettet mot både Native (LLVM) og Wasm-GC, med bytevis kompatibilitet med Rust-versjonen av `icode` og JS-versjonen `@i18n.site/icode` via little-endian trådprotokoll.

Felt av samme type grupperes i kolonner og kombineres med bitkomprimering, PFOR-feilretting, segmentert ordbok for strenger samt v128 SIMD-/skalarkanaler for å oppnå både høy gjennomstrømning og lavt kodet volum.

## Installasjon og konfigurasjon

Legg til runtime-avhengigheter i prosjektet og installer kommandolinjeverktøyet for kodegenerering:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Konfigurer `moon.pkg` i pakkenkatalogen som krever koding og avkoding (ved å bruke MoonBits navnerom for eksterne verktøyattributter `#icode.*`, kompilatoren gir null advarsler, ingen advarsler trenger å undertrykkes):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Kom i gang raskt

Merk strukturen eller enumerasjonen med `#icode._` (eller merk dem separat med `#icode.encode` / `#icode.decode`):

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

Kjør `icode-gen` for å generere `*.icode.mbt`-kode for kodning og avkodning i samme katalog (bruk `icode-gen --check` i CI-valideringsmodus):

```bash
icode-gen
icode-gen --check
```

Serialiser eller deserialiser direkte i forretningskoden:

```moonbit
// Direkte kodning og avkodning
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Gjenbruk utdatabufferen for å redusere minnetildeling
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Egendefinert øvre grense for avkodningslengde (beskyttelse mot ondsinnede, feilformede inndata)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Moduloppbygging

- `anydb/icode/lib`: Kjernen for kolonnebasert binær runtime (`Encode`, `Decode`, `Out`, `IcodeError`, SIMD- og skalarkomprimeringsavkodere)
- `anydb/icode/ast`: et bibliotek for syntaksanalyse og kodegenerering av `#icode.*`-syntaks basert på `moonbitlang/parser`
- `anydb/icode/icode-gen`: Uavhengig, kjørbart kodegenereringsverktøy `icode-gen` som skanner kildekoden og genererer `*.icode.mbt`

## Ytelsesvurdering

Basert på fire benchmarksett – `log`, `mesh`, `minecraft_savedata` og `mk48` – sammenlignes offisielle `moonbitlang/protobuf` og `@json` under Native (Apple M2 Max) og Wasm-GC (moonrun release):

- I forhold til `moonbitlang/protobuf`: geometrisk gjennomsnittlig forbedring i serialiseringsgjennomstrømning for begge målplattformene på 16,5x (Native 31,0x, Wasm-GC 8,8x), deserialisering på 10,8x (Native 8,9x, Wasm-GC 13,0x), opprinnelig størrelse redusert med 57,5 %
- I forhold til `core/json`: geometrisk gjennomsnittlig forbedring i serialiseringsgjennomstrømning for begge målplattformene på 23,6x (Native 33,1x, Wasm-GC 16,8x), deserialisering på 28,8x (Native 26,7x, Wasm-GC 31,1x), opprinnelig størrelse redusert med 87,6 %

![Sammenligning av serialiserings- og deserialiseringsgjennomstrømning i MoonBit (Native og Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Sammenligning av kodet volum i MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
