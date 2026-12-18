# anydb/icode

MoonBit veergude baasil töötav binaarse serialiseerimise ja deserialiseerimise teek, mis toetab kahte sihtplatvormi (Native (LLVM) ja Wasm-GC) ning on väikese lõpupärisusega protokolli poolest bait-tasemel ühilduv Rusti versiooni `icode` ning JS-i versiooni `@i18n.site/icode`ga.

Sama tüüpi väljad on veergudeks ümber korraldatud, kombineerituna bitikompressiooni, PFOR-i erandite parandamise, stringide segmenteeritud sõnastiku ning v128 SIMD- ja skalaarkanalitega, tagades nii suure läbilaskevõime kui ka väikese kodeerimismahtu.

## Paigaldamine ja konfiguratsioon

Lisage projekti käitusajast sõltuvused ning installige koodi genereerimise käsureatööriist:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Konfigureerige `moon.pkg` paketikataloogis, kus on vaja kodeerimist ja dekodeerimist (kasutades MoonBiti väliste tööriistade atribuutide nimeruumi `#icode.*`; kompilaator ilma hoiatusteta, ei ole vaja ühtegi hoiatust keelata):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Kiire algus

Märkige struktuuril või enumil `#icode._` (või eraldi `#icode.encode` / `#icode.decode`):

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

Käivitage `icode-gen`, et genereerida samas kataloogis kodeerimis- ja dekodeerimiskoodi failid `*.icode.mbt` (CI kontrollrežiimis kasutage `icode-gen --check`):

```bash
icode-gen
icode-gen --check
```

Serialiseerige või deserialiseerige otse ärikoodis:

```moonbit
// Otse kodeerimine ja dekodeerimine
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Väljundpuhvri taaskasutamine mälueralduste vähendamiseks
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Kohandatud dekodeerimise pikkuse ülempiir (kahjulike moonutatud sisendite vältimiseks)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Moodulite koostis

- `anydb/icode/lib`: põhiline veergude baasil töötav binaarne käitusajateek (`Encode`, `Decode`, `Out`, `IcodeError`, SIMD- ja skalaarkompressiooni dekodeerijad)
- `anydb/icode/ast`: `moonbitlang/parser`-i põhine `#icode.*` süntaksi analüüsi- ja koodigeneraatoriteek
- `anydb/icode/icode-gen`: iseseisev täidetav koodigeneraatoritööriist `icode-gen`, mis skaneerib lähtekoodi ja genereerib failid `*.icode.mbt`

## Jõudluse hindamine

Nelja baasandmestikku (`log`, `mesh`, `minecraft_savedata`, `mk48`) alusel võrreldi ametlikku `moonbitlang/protobuf` ja `@json` platvormidel Native (Apple M2 Max) ning Wasm-GC (moonrun release):

- Võrreldes `moonbitlang/protobuf`-iga: kahe sihtmärgi seerialiseerimise geomeetriline keskmine läbilaskevõime tõusis 16.5x (Native 31.0x, Wasm-GC 8.8x), desseerialiseerimise läbilaskevõime 10.8x (Native 8.9x, Wasm-GC 13.0x), algne maht vähenes 57.5%
- Võrreldes `core/json`-iga: kahe sihtmärgi seerialiseerimise geomeetriline keskmine läbilaskevõime tõusis 23.6x (Native 33.1x, Wasm-GC 16.8x), desseerialiseerimise läbilaskevõime 28.8x (Native 26.7x, Wasm-GC 31.1x), algne maht vähenes 87.6%

![MoonBiti seerialiseerimise ja desseerialiseerimise läbilaskevõime võrdlus (Native ja Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBiti kodeerimismahtu võrdlus (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
