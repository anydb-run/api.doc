# anydb/icode

MoonBit-ի սյունակային բինար սերիալացման և դեսերիալացման գրադարան՝ նախատեսված Native (LLVM) և Wasm-GC երկու թիրախների համար, որը Rust-ի `icode`-ի և JS-ի `@i18n.site/icode`-ի հետ ապահովում է փոքր-երկվական կարգի հաղորդագրական նորմի բայթ առ բայթ փոխհամաճայնությունը։

Նույնատիպ դաշտերը վերակազմվում են ըստ սյունակների, համատեղելով բիթային սեղմումը, PFOR բացառությունների շտկումը, տեքստային բաժինների բառարանը և v128 SIMD / սկալյար ալիքները՝ ապահովելով թե՛ բարձր անցողունակություն, թե՛ կոդավորման փոքր ծավալ։

## Տեղադրում և կարգավորում

Նախագծում ավելացրեք ռունթայմ կախվածությունը և տեղադրեք կոդի գեներացման հրամային գծի գործիքը՝

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Այն պակետի պատվերում, որտեղ անհրաժեշտ է կոդավորում և վերծանում, կարգավորեք `moon.pkg`-ը (օգտագործելով MoonBit-ի արտաքին գործիքների հատկությունների անվանատարածքը՝ `#icode.*`։ կոդավորիչը զրոյական նախազգուշացումներ է տալիս, որևէ նախազգուշացում անջատելու կարիք չկա):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Արագ սկսել

Կառուցվածքային կամ հաշվարկվող տիպի վրա նշեք `#icode._` (կամ առանձին նշեք `#icode.encode` / `#icode.decode`):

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

Գործարկեք `icode-gen`-ը՝ նույն պատկերումում `*.icode.mbt` կոդավորման-դեսերիալացման կոդը գեներացնելու համար (CI ստուգման ռեժիմում օգտագործվում է `icode-gen --check`)՝

```bash
icode-gen
icode-gen --check
```

Գործարար կոդում անմիջապես սերիալացրեք կամ դեսերիալացրեք՝

```moonbit
// Անմիջական կոդավորում և դեսերիալացում
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Ելքային բուֆերի վերօգտագործում՝ հիշողության հատկացումները նվազեցնելու համար
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Դեսերիալացման երկարության սահմանափակում (չարամիտ ձևախախտված մուտքերից պաշտպանվելու համար)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Մոդուլների կազմ

- `anydb/icode/lib`՝ հիմնական սյունակային բինար ռունթայմ (`Encode`, `Decode`, `Out`, `IcodeError`, SIMD և սկալյար սեղմման դեսերիալացուցիչներ)
- `anydb/icode/ast`՝ `moonbitlang/parser`-ի հիման վրա `#icode.*` սինտաքսի վերծանման և կոդի գեներացման գրադարան
- `anydb/icode/icode-gen`՝ ինքնուրույն գործարկվող կոդի գեներացման գործիք `icode-gen`-ը, որը սկանավորում է սկզբնաղբյուրը և գեներացնում `*.icode.mbt`

## Արդյունավետության գնահատում

`log`, `mesh`, `minecraft_savedata` և `mk48` չորս հենանիշային խմբերի հիման վրա՝ Native (Apple M2 Max) և Wasm-GC (moonrun release) միջավայրերում համեմատվում են պաշտոնական `moonbitlang/protobuf`-ը և `@json`-ը՝

- `moonbitlang/protobuf`-ի համեմատ՝ երկու թիրախների երկրաչափական միջին արտադրողականությունը սերիալացման դեպքում աճել է 16.5x (Native՝ 31.0x, Wasm-GC՝ 8.8x), դեսերիալացման դեպքում՝ 10.8x (Native՝ 8.9x, Wasm-GC՝ 13.0x). Սկզբնական ծավալը նվազել է 57.5%-ով
- `core/json`-ի համեմատ՝ երկու թիրախների երկրաչափական միջին արտադրողականությունը սերիալացման դեպքում աճել է 23.6x (Native՝ 33.1x, Wasm-GC՝ 16.8x), դեսերիալացման դեպքում՝ 28.8x (Native՝ 26.7x, Wasm-GC՝ 31.1x). Սկզբնական ծավալը նվազել է 87.6%-ով

![MoonBit-ի սերիալացման և դեսերիալացման արտադրողականության համեմատություն (Native և Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit-ի կոդավորման ծավալի համեմատությունը (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
