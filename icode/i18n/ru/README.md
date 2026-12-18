# anydb/icode

Колоночная бинарная библиотека сериализации и десериализации MoonBit для двойных целевых платформ Native (LLVM) и Wasm-GC, обеспечивающая побайтовую совместимость little-endian wire-протокола с Rust-версией `icode` и JS-версией `@i18n.site/icode`.

Однотипные поля группируются по колонкам; в сочетании со сжатием битов, PFOR-исправлением исключений, сегментированным словарём строк и v128 SIMD / скалярными каналами достигается баланс высокой пропускной способности и минимального объёма кодирования。

## Установка и настройка

Добавьте в проект зависимость рантайма и установите CLI-инструмент генерации кода:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Настройте `moon.pkg` в директории пакетов, где требуется кодирование/декодирование (с использованием пространства имён атрибутов внешних инструментов MoonBit `#icode.*`; компилятор не выдаёт предупреждений, отключать какие-либо оповещения не нужно):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Быстрый старт

Добавьте аннотацию `#icode._` к структуре или перечислению (либо укажите отдельно `#icode.encode` / `#icode.decode`):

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

Запустите `icode-gen` для генерации кода кодирования/декодирования `*.icode.mbt` в том же каталоге (режим проверки CI: `icode-gen --check`):

```bash
icode-gen
icode-gen --check
```

Сериализуйте или десериализуйте непосредственно в бизнес-коде:

```moonbit
// Прямое кодирование и декодирование
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Переиспользование выходного буфера для снижения выделения памяти
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Кастомный лимит длины декодирования (защита от злонамеренных некорректных входных данных)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Состав модулей

- `anydb/icode/lib`: основной колоночный бинарный рантайм (`Encode`, `Decode`, `Out`, `IcodeError`, SIMD- и скалярные сжимающие декодеры)
- `anydb/icode/ast`: библиотека парсинга синтаксиса `#icode.*` и генерации кода на основе `moonbitlang/parser`
- `anydb/icode/icode-gen`: автономный исполняемый инструмент генерации кода `icode-gen`, сканирующий исходный код и генерирующий `*.icode.mbt`

## Оценка производительности

На основе четырёх наборов бенчмарков `log`, `mesh`, `minecraft_savedata`, `mk48` — сравнение официального `moonbitlang/protobuf` и `@json` в средах Native (Apple M2 Max) и Wasm-GC (moonrun release):

- По сравнению с `moonbitlang/protobuf`: геометрическое среднее прироста пропускной способности сериализации для обеих целевых платформ — в 16,5 раза (Native — в 31,0 раза, Wasm-GC — в 8,8 раза), десериализации — в 10,8 раза (Native — в 8,9 раза, Wasm-GC — в 13,0 раза), исходный размер уменьшился на 57,5%
- По сравнению с `core/json`: геометрическое среднее прироста пропускной способности сериализации для обеих целевых платформ — в 23,6 раза (Native — в 33,1 раза, Wasm-GC — в 16,8 раза), десериализации — в 28,8 раза (Native — в 26,7 раза, Wasm-GC — в 31,1 раза), исходный размер уменьшился на 87,6%

![Сравнение пропускной способности сериализации и десериализации в MoonBit (Native и Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Сравнение объёма кодирования MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
