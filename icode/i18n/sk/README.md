# anydb/icode

MoonBit knižnica na sloupcovú binárnu serializáciu a deserializáciu určená pre dva cieľové prostredia: Native (LLVM) a Wasm-GC; zachováva po-bytovú interoperabilitu protokolu s malou endianovaným radením s verziou `icode` v Ruste aj s verziou `@i18n.site/icode` v JS.

Pole rovnakeho typu sa reorganizujú do stĺpcov a kombinujú sa s bitovou kompresiou, opravou výnimiek PFOR, segmentovaným slovníkom reťazcov a v128 SIMD / skalárnym kanálom, čím sa dosahuje vysoká priepustnosť aj malý kódovací objem.

## Inštalácia a konfigurácia

Do projektu pridajte prevádzkovú závislosť a nainštalujte príkazový nástroj na generovanie kódu:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

V adresári balíka, v ktorom je potrebné kódovanie a dekódovanie, nakonfigurujte `moon.pkg` (s použitím priestoru mien atribútov externých nástrojov MoonBit `#icode.*`; kompilátor nevydáva žiadne varovania, nie je potrebné vypínať žiadne upozornenia):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Rýchly štart

Na štruktúru alebo výčet pridajte anotáciu `#icode._` (alebo samostatne `#icode.encode` / `#icode.decode`):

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

Spustite `icode-gen` a vygenerujte kód na kódovanie a dekódovanie `*.icode.mbt` v rovnakom adresári (na overenie v CI použite `icode-gen --check`):

```bash
icode-gen
icode-gen --check
```

V aplikačnom kóde priamo serializujte alebo deserializujte:

```moonbit
// Priame kódovanie a dekódovanie
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Zdieľanie výstupného vyrovnávacieho búfera na zníženie alokácie pamäte
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Vlastný horný limit dĺžky pri dekódovaní (ochrana pred škodlivými deformovanými vstupmi)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Zloženie modulov

- `anydb/icode/lib`: jadrový prevádzkový rámec pre sloupcovú binárnu serializáciu (`Encode`, `Decode`, `Out`, `IcodeError`, SIMD a skalárne kompresné dekodéry)
- `anydb/icode/ast`: knižnica na analýzu syntaxe `#icode.*` a generovanie kódu založená na `moonbitlang/parser`
- `anydb/icode/icode-gen`: samostatný spustiteľný nástroj na generovanie kódu `icode-gen`, ktorý prehľadáva zdrojový kód a generuje súbory `*.icode.mbt`

## Hodnotenie výkonu

Na základe štyroch benchmarkových súborov `log`, `mesh`, `minecraft_savedata` a `mk48` porovnávame oficiálne `moonbitlang/protobuf` a `@json` v prostrediach Native (Apple M2 Max) a Wasm-GC (moonrun release):

- V porovnaní s `moonbitlang/protobuf`: geometrický priemer priepustnosti serializácie pre obe ciele vzrástol o 16,5-násobok (Native 31,0-násobok, Wasm-GC 8,8-násobok), deserializácie o 10,8-násobok (Native 8,9-násobok, Wasm-GC 13,0-násobok), pôvodná veľkosť sa zmenšila o 57,5 %
- V porovnaní s `core/json`: geometrický priemer priepustnosti serializácie pre obe ciele vzrástol o 23,6-násobok (Native 33,1-násobok, Wasm-GC 16,8-násobok), deserializácie o 28,8-násobok (Native 26,7-násobok, Wasm-GC 31,1-násobok), pôvodná veľkosť sa zmenšila o 87,6 %

![Porovnanie priepustnosti serializácie a deserializácie v MoonBit (Native a Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Porovnanie objemu kódovania v MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
