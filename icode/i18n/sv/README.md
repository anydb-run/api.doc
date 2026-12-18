# anydb/icode

MoonBit-bibliotek för kolumnär binärserialisering och deserialisering, riktat mot både Native (LLVM) och Wasm-GC, med byte-för-byte-kompatibel litenändians wireprotokoll gentemot Rust-versionen av `icode` samt JS-versionen av `@i18n.site/icode`.

Fält av samma typ omgrupperas per kolumn, kombinerat med bitkompression, PFOR-undantagsreparation, strängsegmentdictioner samt v128 SIMD- och skalarkanaler, för att balansera hög genomsättning mot låg kodningsstorlek.

## Installation och konfiguration

Lägg till runtimeberoenden i projektet och installera det kodgenererande kommandoradsverktyget:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Konfigurera `moon.pkg` i paketkatalogen där kodning och avkodning krävs (använder MoonBits externa verktygsattributnamnrymd `#icode.*`; kompilatorn ger noll varningar, ingen varningsundertryckning behövs):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Snabbstart

Annotera strukturer eller enumereringar med `#icode._` (eller annotera separat med `#icode.encode` / `#icode.decode`):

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

Kör `icode-gen` för att generera kodnings-/avkodningskod i `*.icode.mbt` i samma katalog (använd `icode-gen --check` för CI-verifieringsläge):

```bash
icode-gen
icode-gen --check
```

Serialisera eller deserialisera direkt i affärskoden:

```moonbit
// Direkt kodning och avkodning
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Återanvänd utdatabufferten för att minska minnesallokeringar
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Anpassad maximal avkodningslängd (skydd mot skadliga deformerade indata)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Modulsammansättning

- `anydb/icode/lib`: central kolumnär binär runtime (`Encode`, `Decode`, `Out`, `IcodeError`, SIMD- och skalarkomprimeringsavkodare)
- `anydb/icode/ast`: ett bibliotek för `#icode.*`-syntaxanalys och kodgenerering baserat på `moonbitlang/parser`
- `anydb/icode/icode-gen`: fristående exekverbar kodgenererare `icode-gen` som skannar källkoder och genererar `*.icode.mbt`

## Prestandatester

Baserat på fyra benchmarkgrupper – `log`, `mesh`, `minecraft_savedata` och `mk48` – jämförs den officiella `moonbitlang/protobuf` med `@json` under Native (Apple M2 Max) respektive Wasm-GC (moonrun release):

- Jämfört med `moonbitlang/protobuf`: geometriskt medelvärdet för genomsättningshastighet vid serialisering (båda målen) ökade med 16,5x (Native 31,0x, Wasm-GC 8,8x), vid avserialisering med 10,8x (Native 8,9x, Wasm-GC 13,0x), och den ursprungliga storleken minskade med 57,5 %
- Jämfört med `core/json`: geometriskt medelvärdet för genomsättningshastighet vid serialisering (båda målen) ökade med 23,6x (Native 33,1x, Wasm-GC 16,8x), vid avserialisering med 28,8x (Native 26,7x, Wasm-GC 31,1x), och den ursprungliga storleken minskade med 87,6 %

![Jämförelse av genomsättningshastighet vid serialisering och avserialisering i MoonBit (Native och Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit – jämförelse av kodningsstorlek (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
