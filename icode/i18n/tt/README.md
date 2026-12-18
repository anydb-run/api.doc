# anydb/icode

Native (LLVM) һәм Wasm-GC максатларына юнәлтелгән MoonBit баганалы икеле сериаллаштыру һәм десериаллаштыру китапханәсе; ул Rust версиясендәге `icode` һәм JS версиясендәге `@i18n.site/icode` белән кечкенә очлык тәртип протоколы буенча байт саен үзара тәэмин ителә.

Охшаш кырлар баганалар буенча яңадан төзелә; бит кысу, PFOR аномалияләрен төзәтү, юлларны бүлеп сүзлеккә салу һәм v128 SIMD / скаляр каналлар бергә кулланылып, югары үткәрүчәнлек һәм кодлау күләменең кечкенә булуы берьюлы тәэмин ителә.

## Урнаштыру һәм көйләү

Проектка эш вакытындагы бәйлелекләрне өстәп, код генерациясе өчен командасыз коралны урнаштырыгыз:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Кодлау һәм декодлау кирәк булган пакет каталогында `moon.pkg` файлын көйләү (MoonBit тышкы кораллары атрибутлар исемлеген `#icode.*` кулланып, компилятор бернинди кисәтү дә бирми, бернинди кисәтүне дә сүндерергә кирәкми):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Тиз башлау

Структурага яки перечислениегә `#icode._` билгесен куеп (яки аерым `#icode.encode` / `#icode.decode` билгеләрен куеп):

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

`icode-gen` коралын эшләтеп, шул ук каталогта `*.icode.mbt` кодлау-декодлау кодларын булдырыгыз (CI тикшерү режимында `icode-gen --check` кулланыгыз):

```bash
icode-gen
icode-gen --check
```

Эш кодында турыдан-туры сериаллаштырыгыз яки десериаллаштырыгыз:

```moonbit
// Турыдан-туры кодлау һәм декодлау
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Хәтер бүленешен киметү өчен чыгу буферын кабат куллану
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Декодлау озынлыгының махсус югары чиге (явыз ниятле бозылган керешләрнең алдын алу өчен)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Модульләр составы

- `anydb/icode/lib`: төп баганалы икеле эш вакыты мохите (`Encode`, `Decode`, `Out`, `IcodeError`, SIMD һәм скаляр кысу декодерлары)
- `anydb/icode/ast`: `moonbitlang/parser` нигезендәге `#icode.*` синтаксисын эшкәртү һәм код генерацияләү китапханәсе
- `anydb/icode/icode-gen`: мөстәкыйль башкарыла торган `icode-gen` код генерациясе коралы; ул чыганак кодны тикшереп, `*.icode.mbt` файлларын булдыра

## Җитештерүчәнлекне бәяләү

`log`, `mesh`, `minecraft_savedata` һәм `mk48` стандарт сынау җыелмалары нигезендә, Native (Apple M2 Max) һәм Wasm-GC (moonrun release) шартларында рәсми `moonbitlang/protobuf` белән `@json` белән чагыштыру:

- `moonbitlang/protobuf` белән чагыштырганда: ике максат платформасында сериаллаштыруның геометрик уртача җитештерүчәнлеге 16.5xка арта (Native 31.0x, Wasm-GC 8.8x), десериаллаштыру 10.8xка арта (Native 8.9x, Wasm-GC 13.0x), башлангыч күләм 57.5%ка кими
- `core/json` белән чагыштырганда: ике максат платформасында сериаллаштыруның геометрик уртача җитештерүчәнлеге 23.6xка арта (Native 33.1x, Wasm-GC 16.8x), десериаллаштыру 28.8xка арта (Native 26.7x, Wasm-GC 31.1x), башлангыч күләм 87.6%ка кими

![MoonBit сериаллаштыруы һәм десериаллаштыруы җитештерүчәнлеген чагыштыру (Native һәм Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit кодлау күләмен чагыштыру (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
