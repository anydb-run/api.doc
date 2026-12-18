# anydb/icode

MoonBit on Native- (LLVM) ja Wasm-GC-tavoitteille suunnattu sarakemuotoinen binääriserialisointi- ja deserialisointikirjasto, joka on täysin yhteensopiva Rust-version `icode`n ja JS-version `@i18n.site/icode`n little-endian-linjaprotokollan kanssa tavutasolla.

Samankaltaiset kentät uudelleenjärjestetään sarakemuotoon, ja yhdistetään bittipakkaus, PFOR-poittoarvojen korjaus, jaksoteltu merkkijonodictionary sekä v128 SIMD-/skaalari-kanavat saavuttaakseen korkean läpäisykyvyn ja pienen koodatun koon.

## Asennus ja konfiguraatio

Lisää ajonaikariippuvuudet hankkeeseen ja asenna koodigenerointityökalu komentoriviltä:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Määritä `moon.pkg` koodausta ja purkua tarvitsevan paketin hakemistossa (käytä MoonBitin ulkoisten työkalujen attribuuttinimiavaruutta `#icode.*`; kääntäjä ei anna varoituksia, eikä mitään varoituksia tarvitse poistaa käytöstä):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Nopea aloitus

Lisää struct- tai enum-tyyppiin `#icode._`-merkintä (tai merkitse erikseen `#icode.encode` / `#icode.decode`):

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

Ajaa `icode-gen` generoimaan `*.icode.mbt`-koodaus/jäsennyskoodi samaan hakemistoon (CI-validointitilassa käytetään `icode-gen --check`):

```bash
icode-gen
icode-gen --check
```

Serialisoi tai deserialisoi suoraan liiketoimintakoodissa:

```moonbit
// Suora koodaus ja jäsennys
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Tulostuspuskurin uudelleenkäyttö vähentää muistivaraust
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Määrittele mukautettu jäsennyspituuden yläraja (suojaa haitallisilta virheellisiltä syötteiltä)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Moduulirakenne

- `anydb/icode/lib`: sarakemuotoisen binääriserialisoinnin ydinajonaika (`Encode`, `Decode`, `Out`, `IcodeError`, SIMD- ja skaalari-pakkausjäsennin)
- `anydb/icode/ast`: `moonbitlang/parser`-kirjastoon perustuva `#icode.*`-syntaksin jäsennys- ja koodigeneraattorikirjasto
- `anydb/icode/icode-gen`: itsenäinen suoritettava koodigenerointityökalu `icode-gen`, joka skannaa lähdekoodin ja generoi `*.icode.mbt`

## Suorituskykytestit

Neljän vertailuryhmän (`log`, `mesh`, `minecraft_savedata`, `mk48`) pohjalta, vertailussa virallista `moonbitlang/protobuf`:aa ja `@json`:ta Native-ympäristössä (Apple M2 Max) ja Wasm-GC-ympäristössä (moonrun release):

- Verrattuna `moonbitlang/protobuf`-kirjastoon: serialisoinnin suorituskyvyn geometrinen keskiarvo molemmilla kohdealustoilla oli 16,5-kertainen (Native 31,0-kertainen, Wasm-GC 8,8-kertainen), deserialisoinnin 10,8-kertainen (Native 8,9-kertainen, Wasm-GC 13,0-kertainen), ja alkuperäinen koko pieneni 57,5 %
- Verrattuna `core/json`-kirjastoon: serialisoinnin suorituskyvyn geometrinen keskiarvo molemmilla kohdealustoilla oli 23,6-kertainen (Native 33,1-kertainen, Wasm-GC 16,8-kertainen), deserialisoinnin 28,8-kertainen (Native 26,7-kertainen, Wasm-GC 31,1-kertainen), ja alkuperäinen koko pieneni 87,6 %

![MoonBitin serialisointi- ja deserialisointisuorituskyvyn vertailu (Native ja Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBitin koodatun koon vertailu (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
