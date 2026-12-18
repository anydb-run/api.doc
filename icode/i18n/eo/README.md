# anydb/icode

Duobla-cela (LLVM kaj Wasm-GC) kolumna binara serialiga kaj malserialiga biblioteko por MoonBit, kiu laŭ malgranda-endiana linia protokolo restas baito-post-baito interŝanĝebla kun la Rusta `icode` kaj la JS-a `@i18n.site/icode`.

Kampoj de la sama tipo estas reorganizitaj laŭ kolumnoj kaj kombinitaj kun bita kunpremado, PFOR-esceptkompensado, segmentita ĉena vortaro kaj v128 SIMD / skalaraj kanaloj, tiel kunligante altan trafluon kaj malgrandan kodan volumenon.

## Instalado kaj agordo

Aldonu la rultempan dependon al la projekto kaj instalu la komandlinian kodogeneran ilon:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

En la direktorio de pakaĵo, kiu bezonas kodadon kaj malkodadon, agordu `moon.pkg` (uzante la nomspacon de atributoj por eksteraj iloj de MoonBit `#icode.*`; la kompililo ne raportas avertojn, do neniu averto bezonas esti malŝaltita):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Rapida komenco

Marku strukturon aŭ enumeron per `#icode._` (aŭ aparte per `#icode.encode` / `#icode.decode`):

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

Rulu `icode-gen` por generi en la sama dosierujo la kodan kaj malkodan kodon `*.icode.mbt` (por kontrola reĝimo en CI uzu `icode-gen --check`):

```bash
icode-gen
icode-gen --check
```

En la aplika kodo rekte serialigu aŭ malserialigu:

```moonbit
// Rekta kodado kaj malkodado
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Reuzu la eligan buferon por redukti memorallokadon
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Agordu propran supran limon por la malkoda longo (por preventi malicajn misformitajn enigojn)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Modulaj komponantoj

- `anydb/icode/lib`: la kerna rultempaĵo por kolumna binara traktado (`Encode`, `Decode`, `Out`, `IcodeError`, kaj la kunpremaj kaj malkodaj aparatoj por SIMD kaj skalaraj valoroj)
- `anydb/icode/ast`: biblioteko por sintaksa analizado kaj kodo-generado de `#icode.*` surbaze de `moonbitlang/parser`
- `anydb/icode/icode-gen`: memstara plenumigebla kodogenera ilo `icode-gen`, kiu skanas la fontkodon kaj generas `*.icode.mbt`

## Rendimentaj komparoj

Surbaze de la kvar benchmarkaj grupoj `log`, `mesh`, `minecraft_savedata`, `mk48`, komparu la oficialajn `moonbitlang/protobuf` kaj `@json` sub Native (Apple M2 Max) kaj Wasm-GC (moonrun release):

- Kompare kun `moonbitlang/protobuf`: la geometria meznombro de trapoŝto por seriado (du celoj) pliiĝis je faktoro 16,5 (Native 31,0, Wasm-GC 8,8); tiu de malkodado pliiĝis je faktoro 10,8 (Native 8,9, Wasm-GC 13,0); la origina volumeno malpliiĝis je 57,5%
- Kompare kun `core/json`: la geometria meznombro de trapoŝto por seriado (du celoj) pliiĝis je faktoro 23,6 (Native 33,1, Wasm-GC 16,8); tiu de malkodado pliiĝis je faktoro 28,8 (Native 26,7, Wasm-GC 31,1); la origina volumeno malpliiĝis je 87,6%

![Komparo de la trapoŝto de seriado kaj malkodado en MoonBit (Native kaj Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Koda volumeno-komparo en MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
