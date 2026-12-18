# anydb/icode

MoonBit er dálkóðuð bínær sýndunar- og endursýndunarlausn fyrir tvö mark: Native (LLVM) og Wasm-GC, sem varðveitir baithámarkandi samræmi við litleiðarprótókollina hjá Rust-útgáfunni `icode` og JS-útgáfunni `@i18n.site/icode`

Svipuð svið eru endurskipulögð í dálka og, með bitatjöppun, PFOR-frávíkunarleiðréttingu, brotnu orðasafni strengja og v128 SIMD- og skalarspori, er bæði hátt flæði og lítil kóðunarstærð tryggð

## Uppsetning og stilling

Bættu keyrslutímaheftingum við verkefnið og settu upp skipanalínutækið fyrir kóðagerð:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Í möppunni fyrir pakkana sem krefjast kóðunar og afkóðunar skal stilla `moon.pkg` (með eiginleikaskvæðinu `#icode.*` fyrir MoonBit-utverkfæri, núll viðvaranir frá safninu, ekki þarf að loka neinum viðvönum):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Fljótleg upphaf

Merktu strúktúr eða enum með `#icode._` (eða merktu `#icode.encode` / `#icode.decode` sérstaklega):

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

Keyrðu `icode-gen` til að búa til kóða fyrir kóðun og afkóðun í `*.icode.mbt` í sömu möppu (í CI-staðfestingarstillingu notar þú `icode-gen --check`):

```bash
icode-gen
icode-gen --check
```

Beittu sýndun eða endursýndun beint í viðskiptakóðanum:

```moonbit
// Bein kóðun og afkóðun
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Endurnýta úttakshlaut til að draga úr minnisúthlutun
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Sértæk hámarkslengd afkóðunar (til að koma í veg fyrir illgjarnar óreglulegar inntökur)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Einingaskipulag

- `anydb/icode/lib`: Kjarninn í dálkóðaðri bínær keyrslutíma (`Encode`, `Decode`, `Out`, `IcodeError`, SIMD- og skalar-tjöppunarafkóðarar)
- `anydb/icode/ast`: Safn fyrir `#icode.*`-málsgreiningu og kóðagerð sem byggist á `moonbitlang/parser`
- `anydb/icode/icode-gen`: Sjálfstætt keyrslanlegt kóðagerðartæki `icode-gen` sem skannar frumkóða og býr til `*.icode.mbt`

## Afkastamælingar

Á grundvelli fjögurra viðmiðunarsafna — `log`, `mesh`, `minecraft_savedata`, `mk48` — er borið saman við opinberu `moonbitlang/protobuf` og `@json` á Native (Apple M2 Max) og Wasm-GC (moonrun release):

- Í samanburði við `moonbitlang/protobuf`: Geometriskt meðaltal röðunarflutningsgetu fyrir bæði markmið jókst um 16,5x (Native 31,0x, Wasm-GC 8,8x), frá rökun jókst um 10,8x (Native 8,9x, Wasm-GC 13,0x), upprunaleg stærð minnkaði um 57,5%
- Í samanburði við `core/json`: Geometriskt meðaltal röðunarflutningsgetu fyrir bæði markmið jókst um 23,6x (Native 33,1x, Wasm-GC 16,8x), frá rökun jókst um 28,8x (Native 26,7x, Wasm-GC 31,1x), upprunaleg stærð minnkaði um 87,6%

![Samanburður flutningsgetu MoonBit í röðun og frá rökun (Native og Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Samanburður á kóðunarstærð MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
