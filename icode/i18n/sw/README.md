# anydb/icode

Maktaba ya usafirishaji na kurejesha data ya binari kwa umbo la safu ya MoonBit, iliyolenga malengo mawili ya Native (LLVM) na Wasm-GC; inafanana baiti kwa baiti na `icode` ya Rust pamoja na `@i18n.site/icode` ya JS kwa utaratibu wa little-endian.

Viwanja vya aina moja havunjwa na kupangwa upya kulingana na safu, huku vikichanganywa na ukombozi wa biti, urejeshaji wa hitilafu za PFOR, kamusi ya vipande vya mstari, na njia vya v128 SIMD / scalar, ili kuunganisha upakaji kasi wa juu na ukubwa mdogo wa uwekaji.

## Ufungaji na Usanidi

Ongeza utegemezi wa wakati wa utekelezaji kwenye mradi na ufungue zana ya mstari wa amri ya kuzalisha msimbo:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Weiteze `moon.pkg` katika directory ya kundi linalohitaji muundo na uchanganuzi (kutumia mandhari ya sifa za zana za nje za MoonBit `#icode.*`, hakuna arifa yoyote ya kompila, hakuna haja ya kuzimisha tahadhari yoyote):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Mwanzo wa Haraka

Wekee alama `#icode._` kwenye struct au enum (au wekee alama moja kwa moja `#icode.encode` / `#icode.decode`):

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

Fanya `icode-gen` ili kuzalisha msimbo wa kuweka na kurejesha data wa `*.icode.mbt` katika direktori hiyo hiyo (kwa hali ya uthibitishaji ya CI, tumia `icode-gen --check`):

```bash
icode-gen
icode-gen --check
```

Katika msimbo wa biashara, fanya usafirishaji au kurejesha data moja kwa moja:

```moonbit
// Kuweka na kurejesha data moja kwa moja
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Kutumia tena buferu ya tokeo ili kupunguza ugawaji wa kumbukumbu
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Kuweka kikomo cha kipekee cha urefu wa data inayorejeshwa (kuzuia vitendo hatari vya inputi zilizobadilishwa)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Muundo wa Moduli

- `anydb/icode/lib`: mfumo mkuu wa wakati wa utekelezaji wa binari ya safu (`Encode`, `Decode`, `Out`, `IcodeError`, na virejeshaji vya ukombozi vya SIMD na scalar)
- `anydb/icode/ast`: maktaba ya kuchanganua muundo wa `#icode.*` na kizalishaji cha kodi kinachotegemea `moonbitlang/parser`
- `anydb/icode/icode-gen`: zana huru inayoweza kutekelezwa ya kuzalisha msimbo `icode-gen`, inayochanganua msimbo wa chanzo na kuzalisha `*.icode.mbt`

## Tathmini ya Utendaji

Kwa kutumia vikundi vinne vya vipimo vya msingi, `log`, `mesh`, `minecraft_savedata` na `mk48`, linganisha `moonbitlang/protobuf` rasmi pamoja na `@json` chini ya Native (Apple M2 Max) na Wasm-GC (moonrun release):

- Kulingana na `moonbitlang/protobuf`: wastani wa kijiometri wa mtiririko wa muundo kwa lengo mbili umeongezeka 16.5x (Native 31.0x, Wasm-GC 8.8x), uchanganuzi umeongezeka 10.8x (Native 8.9x, Wasm-GC 13.0x), ukubwa asili umepunguzwa kwa 57.5%
- Kulingana na `core/json`: wastani wa kijiometri wa mtiririko wa muundo kwa lengo mbili umeongezeka 23.6x (Native 33.1x, Wasm-GC 16.8x), uchanganuzi umeongezeka 28.8x (Native 26.7x, Wasm-GC 31.1x), ukubwa asili umepunguzwa kwa 87.6%

![Ulinganifu wa mtiririko wa muundo na uchanganuzi wa MoonBit (Native na Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Linganisho la ukubwa wa uwekaji wa MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
