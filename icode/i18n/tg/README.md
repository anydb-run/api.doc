# anydb/icode

Китоби MoonBit барои сериализатсия ва десериализатсияи бинарии сутунӣ барои ду ҳадаф — Native (LLVM) ва Wasm-GC — ки бо версияи Rust-и `icode` ва версияи JS-и `@i18n.site/icode` дар протоколи байт-ба-байт бо тартиби little-endian комилан мутобиқ аст.

Майдонҳои ҳамнавъро бо сутунҳо аз нав ташкил карда, бо фишурдасозии битӣ, ислоҳи истисноҳои PFOR, луғати қисмбандишудаи сатрҳо ва каналҳои v128 SIMD / скалярӣ якҷо карда, ҳам суръати баланд ва ҳам ҳаҷми хурди рамзгузориро таъмин мекунанд.

## Насб ва танзим

Дар лоиҳа вобастагиҳои вақти иҷроро илова карда, абзори сатри фармон барои тавлиди рамзро насб кунед:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Дар пахши бастаҳое, ки ба кодбандӣ ва декодбандӣ ниёз доранд, `moon.pkg`-ро танзим кунед (бо истифода аз фазои номгузории хусусиятҳои абзорҳои берунии MoonBit — `#icode.*`; компилятор ҳеҷ огоҳӣ намедиҳад, хомӯш кардани ҳеҷ як огоҳӣ зарур нест):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Оғози зуд

Ба структура ё перечислени `#icode._`-ро ишора кунед (ё алоҳида `#icode.encode` / `#icode.decode`-ро ишора кунед):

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

`icode-gen`-ро иҷро карда, рамзи рамзгузорӣ ва рамзкушоии `*.icode.mbt`-ро дар ҳамон пахш тавлид кунед (барои реҷаи санҷишии CI аз `icode-gen --check` истифода баред):

```bash
icode-gen
icode-gen --check
```

Дар рамзи тиҷоратӣ мустақиман сериализатсия ё десериализатсия кунед:

```moonbit
// Рамзгузорӣ ва рамзкушоии мустақим
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Истифодаи такрории буфери баромад барои коҳиш додани ҷудокунии хотира
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Маҳдудияти фармоишии дарозии рамзкушоӣ (барои пешгирии воридоти бадхоҳона)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Таркиби модулҳо

- `anydb/icode/lib`: муҳити асосии иҷроии бинарии сутунӣ (`Encode`, `Decode`, `Out`, `IcodeError`, декодерҳои фишурдасозии SIMD ва скалярӣ)
- `anydb/icode/ast`: китобхонаи таҳлили синтаксис ва тавлиди код барои `#icode.*` бар асоси `moonbitlang/parser`
- `anydb/icode/icode-gen`: абзори мустақили иҷрошавандаи `icode-gen` барои тавлиди рамз, ки рамзи манбаъро скан карда, `*.icode.mbt`-ро тавлид мекунад

## Арзёбии самаранокӣ

Бо такя ба чор маҷмӯи санҷишии `log`, `mesh`, `minecraft_savedata` ва `mk48`, дар Native (Apple M2 Max) ва Wasm-GC (moonrun release) муқоиса бо `moonbitlang/protobuf` ва `@json`-и расмӣ анҷом дода шуд:

- Дар муқоиса бо `moonbitlang/protobuf`: миёнаи геометрии ҳаҷми коркарди сериализатсия дар ду ҳадаф 16.5 баробар афзуд (Native 31.0 баробар, Wasm-GC 8.8 баробар), десериализатсия 10.8 баробар афзуд (Native 8.9 баробар, Wasm-GC 13.0 баробар), ҳаҷми ибтидоӣ 57.5% кам шуд
- Дар муқоиса бо `core/json`: миёнаи геометрии ҳаҷми коркарди сериализатсия дар ду ҳадаф 23.6 баробар афзуд (Native 33.1 баробар, Wasm-GC 16.8 баробар), десериализатсия 28.8 баробар афзуд (Native 26.7 баробар, Wasm-GC 31.1 баробар), ҳаҷми ибтидоӣ 87.6% кам шуд

![Муқоисаи ҳаҷми коркарди сериализатсия ва десериализатсияи MoonBit (Native ва Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Муқоисаи ҳаҷми рамзгузории MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
