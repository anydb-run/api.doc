# anydb/icode

„MoonBit" stulpelinė dvejetainio serializavimo ir deserializavimo biblioteka, skirta dviems tikslams – Native (LLVM) ir Wasm-GC – ir per mažiajo galo laiko protokolą byte-in-byte suderinanti su Rust versija `icode` bei JS versija `@i18n.site/icode`.

Vienodo tipo laukai persigruodžiami į stulpelius, derinant bitų kompresiją, PFOR išimčių taisymą, segmentuotą eilučių žodyną bei v128 SIMD / skaliarinius kanalus, taip balansuojant tarp didelio pralaidumo ir mažo koduoto testo dydžio.

## Diegimas ir konfigūravimas

Į projektą įtraukite vykdomojo laiko priklausomybes ir įdiekite kodo generavimo komandinės eilutės įrankį:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Konfigūruokite `moon.pkg` kataloge, kuriame reikalingas kodavimas ir dekodavimas (naudojant MoonBit išorinių įrankių atributų vardyną `#icode.*`; kompiliatorius neskleia įspėjimų, todėl nereikia išjungti jokių):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Pradžia

Struktūroje ar enum žymėjime naudokite `#icode._` (arba atskirai `#icode.encode` / `#icode.decode`):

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

Paleiskite `icode-gen`, kad to paties kataloge sugeneruotumėte `*.icode.mbt` kodavimo ir dekodavimo kodą (CI tikrinimo režimu naudokite `icode-gen --check`):

```bash
icode-gen
icode-gen --check
```

Verslo kode tiesiog serializuokite arba deserializuokite:

```moonbit
// Tiesioginis kodavimas ir dekodavimas
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Išvesties buferio pakartotas naudojimas, kad sumažintume atminties skirstymą
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Pasirinktinis dekodavimo ilgio riba (apsauga nuo kenksmingos deformuotos įvesties)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Modulių sudėtis

- `anydb/icode/lib`: pagrindinis stulpelinio dvejetainio formato vykdomasis laikas (`Encode`, `Decode`, `Out`, `IcodeError`, SIMD ir skaliariniai kompresijos bei dekodavimo moduliai)
- `anydb/icode/ast`: `#icode.*` sintaksės analizės ir kodo generavimo biblioteka, pagrįsta `moonbitlang/parser`
- `anydb/icode/icode-gen`: savarankiškai vykdomas kodo generavimo įrankis `icode-gen`, skenuojantis šaltinio kodą ir generuojantis `*.icode.mbt`

## Našumo vertinimas

Remiantis keturiomis bazinių testų grupėmis – `log`, `mesh`, `minecraft_savedata` ir `mk48` – palyginti oficialius `moonbitlang/protobuf` ir `@json` sprendimus Native (Apple M2 Max) ir Wasm-GC (moonrun release) aplinkose:

- Palyginti su `moonbitlang/protobuf`: dviejų tikslų sekializavimo geometrinis vidutinis našumas padidėjo 16,5 karto (Native – 31,0 karto, Wasm-GC – 8,8 karto), desekializavimo našumas padidėjo 10,8 karto (Native – 8,9 karto, Wasm-GC – 13,0 karto), pradinis dydis sumažėjo 57,5 %
- Palyginti su `core/json`: dviejų tikslų sekializavimo geometrinis vidutinis našumas padidėjo 23,6 karto (Native – 33,1 karto, Wasm-GC – 16,8 karto), desekializavimo našumas padidėjo 28,8 karto (Native – 26,7 karto, Wasm-GC – 31,1 karto), pradinis dydis sumažėjo 87,6 %

![MoonBit sekializavimo ir desekializavimo našumo palyginimas (Native ir Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![„MoonBit" koduoto testo dydžio palyginimas (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
