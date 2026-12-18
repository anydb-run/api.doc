# anydb/icode

Native (LLVM) және Wasm-GC екі нысанына арналған MoonBit бағандық бинарлық сериалдау және десериалдау кітапханасы; Rust нұсқасындағы `icode` және JS нұсқасындағы `@i18n.site/icode`-мен кіші-басымылық тәртібіндегі хаттама бойынша байт сайын өзара әрекеттеседі.

Бірдей типтегі өрістер бағандар бойынша қайта топтастырылып, биттік сығып-жабу, PFOR арқылы ауытқуды түзету, жолдарды бөліп сөздік жасау және v128 SIMD / скалярлық арналар қолданылады, нәтижесінде жоғары өнімділік пен кодтаудың шағын көлемі бір мезетте қамтамасыз етіледі.

## Орнату және баптау

Жобаға жұмыс уақытындағы тәуелділікті қосып, код жасау командтық қатар құралын орнатыңыз:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Кодтау мен декодтау қажет пакет каталогында `moon.pkg`-ды баптаңыз (MoonBit сыртқы құралдардың `#icode.*` атрибуттар кеңістігін қолданыңыз, компиляторда нөл ескерту, ешқандай ескертуді өшіру қажет емес):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Жылдам бастау

Структураға немесе перечислениеға `#icode._` белгісін қойыңыз (немесе жеке-жеке `#icode.encode` / `#icode.decode` белгілерін қойыңыз):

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

`icode-gen` құралын іске қосып, сол каталогтағы `*.icode.mbt` кодтау/декодтау кодтарын жасаңыз (CI тексеру режимінде `icode-gen --check` қолданыңыз):

```bash
icode-gen
icode-gen --check
```

Бизнестік кодта тікелей сериалдау немесе десериалдау жүргізіңіз:

```moonbit
// Тікелей кодтау және декодтау
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Естелік бөлуін азайту үшін шығару буферін қайта пайдалану
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Декодтау ұзындығының кастомдық шегін белгілеу (зиянды бұрмаланған кірістерден қорғау үшін)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Модульдер құрамы

- `anydb/icode/lib`: негізгі бағандық бинарлық жұмыс уақыты модулі (`Encode`, `Decode`, `Out`, `IcodeError`, SIMD және скалярлық сығып-жабу декодерлері)
- `anydb/icode/ast`: `moonbitlang/parser` негізіндегі `#icode.*` синтаксисін талдау және код генерациялау кітапханасы
- `anydb/icode/icode-gen`: дербес орындалатын код жасау құралы `icode-gen`, дереккөз кодты сканерлеп `*.icode.mbt` файлдарын жасайды

## Өнімділікті бағалау

`log`, `mesh`, `minecraft_savedata`, `mk48` төрт топ стандартты тест негізінде Native (Apple M2 Max) және Wasm-GC (moonrun release) ортасында ресми `moonbitlang/protobuf` пен `@json` салыстырылды:

- `moonbitlang/protobuf`-пен салыстырғанда: екі мақсат сериалдау үшін геометриялық орташа өткізгіштік 16,5 есе артты (Native — 31,0 есе, Wasm-GC — 8,8 есе), десериалдау 10,8 есе артты (Native — 8,9 есе, Wasm-GC — 13,0 есе), бастапқы көлем 57,5%-ға азайды
- `core/json`-пен салыстырғанда: екі мақсат сериалдау үшін геометриялық орташа өткізгіштік 23,6 есе артты (Native — 33,1 есе, Wasm-GC — 16,8 есе), десериалдау 28,8 есе артты (Native — 26,7 есе, Wasm-GC — 31,1 есе), бастапқы көлем 87,6%-ға азайды

![MoonBit сериалдау мен десериалдау өткізгіштігін салыстыру (Native және Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit кодтау көлемінің салыстыруы (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
