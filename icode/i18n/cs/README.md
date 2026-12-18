# anydb/icode

Knihovna MoonBit pro sloupcovou binární serializaci a deserializaci cílící na Native (LLVM) i Wasm-GC, zajišťující pobytovou interoperabilitu little-endian linkového protokolu s Rustovou verzí `icode` a JS verzí `@i18n.site/icode`.

Pole stejného typu jsou přeorganizována do sloupců a kombinována s bitovou kompresí, opravou výjimek PFOR, segmentovaným slovníkem řetězců a v128 SIMD / skalárními kanály – za současně vysokou propustností a malým kódovacím objemem.

## Instalace a konfigurace

Do projektu přidejte runtime závislosti a nainstalujte nástroj pro generování kódu z příkazové řádky:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

V adresáři balíku vyžadujícím kódování a dekódování nakonfigurujte `moon.pkg` (použití namespace atributů externích nástrojů MoonBit `#icode.*`, nula varování kompilátoru, není třeba potlačit žádná upozornění):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Rychlý start

Na strukturu nebo enumeraci přidejte anotaci `#icode._` (nebo samostatně `#icode.encode` / `#icode.decode`):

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

Spusťte `icode-gen` pro vygenerování kódu pro kódování a dekódování `*.icode.mbt` ve stejném adresáři (pro ověřovací režim CI použijte `icode-gen --check`):

```bash
icode-gen
icode-gen --check
```

V aplikačním kódu přímo serializujte nebo deserializujte:

```moonbit
// Přímé kódování a dekódování
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Opakované použití výstupního bufferu snižuje alokaci paměti
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Vlastní horní mez délky při dekódování (ochrana proti škodlivě upraveným vstupům)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Složení modulů

- `anydb/icode/lib`: jádrový sloupcový binární runtime (`Encode`, `Decode`, `Out`, `IcodeError`, SIMD a skalární kompresní dekódec)
- `anydb/icode/ast`: knihovna pro analýzu syntaxe `#icode.*` a generování kódu postavená na `moonbitlang/parser`
- `anydb/icode/icode-gen`: samostatný spustitelný nástroj pro generování kódu `icode-gen`, který prochází zdrojový kód a generuje `*.icode.mbt`

## Hodnocení výkonu

Na základě čtyř benchmarkových sad `log`, `mesh`, `minecraft_savedata` a `mk48` porovnání oficiálního `moonbitlang/protobuf` a `@json` v prostředí Native (Apple M2 Max) a Wasm-GC (moonrun release):

- Ve srovnání s `moonbitlang/protobuf`: geometrický průměrný nárůst throughputu serializace na obou cílech 16,5× (Native 31,0×, Wasm-GC 8,8×), nárůst throughputu deserializace 10,8× (Native 8,9×, Wasm-GC 13,0×), snížení původní velikosti o 57,5 %
- Ve srovnání s `core/json`: geometrický průměrný nárůst throughputu serializace na obou cílech 23,6× (Native 33,1×, Wasm-GC 16,8×), nárůst throughputu deserializace 28,8× (Native 26,7×, Wasm-GC 31,1×), snížení původní velikosti o 87,6 %

![Srovnání throughputu serializace a deserializace MoonBit (Native a Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Porovnání objemu kódování v MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
