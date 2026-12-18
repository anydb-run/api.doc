# anydb/icode

’n MoonBit-biblioteek vir kolomgebaseerde binêre serialisering en deserialisering wat na sowel Native (LLVM) as Wasm-GC teiken, met byte-vir-byte interoperabiliteit met die Rust-weergawe `icode` en die JS-weergawe `@i18n.site/icode` gebruikende die klein-einde-volgorde-draadprotokol.

Velde van dieselfde tipe word volgens kolomme hergroepeer en gekombineer met bitkompressie, PFOR-uitsonderingsregstelling, gestratte stringwoordeboeke en v128 SIMD-/skalêre kanale, sodat hoë deurspoed en ’n klein kodeervolume tegelyk verseker word.

## Installasie en konfigurasie

Voeg tydraakafhanklikhede by die projek en installeer die opdragreëlinstrument vir kodegenerering:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Konfigureer `moon.pkg` in die pakketkatalogus waar kodering en dekodering benodig word (gebruik die MoonBit-eksterne-hulpmiddel-eigenskapsruimte `#icode.*`; die kompilator lewer nul waarskuwings en geen waarskuwings hoef onderdruk te word nie):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Vinnige begin

Merk 'n struktuur of enumerasie met `#icode._` (of merk afsonderlik `#icode.encode` / `#icode.decode`):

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

Voer `icode-gen` uit om die `*.icode.mbt`-kode vir kodeer en ontkodeer in dieselfde katalogus te genereer (gebruik `icode-gen --check` in CI-verifikasiemodus):

```bash
icode-gen
icode-gen --check
```

Serialiseer of deserialiseer direk in die bedrijfskode:

```moonbit
// Direkte kodeer en ontkodeer
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Hergebruik die uitvoerbuffer om geheuetoenwysing te verminder
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Pasgemaakte maksimum-ontkodeerlengte (tegen kwaadwillige, misvormde invoer)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Modulesamestelling

- `anydb/icode/lib`: die kern-runtime vir kolomgebaseerde binêre verwerking (`Encode`, `Decode`, `Out`, `IcodeError`, asook SIMD- en skalêre kompressie-ontkodeerders)
- `anydb/icode/ast`: 'n `#icode.*`-sinaksis-analise- en kode-generaatoriese biblioteek gebaseer op `moonbitlang/parser`
- `anydb/icode/icode-gen`: die onafhanklike uitvoerbare kodegenereringstool `icode-gen` wat bronkode skandeer en `*.icode.mbt`-lêers genereer

## Prestasie-evaluering

Op grond van vier maatstafversamelings (`log`, `mesh`, `minecraft_savedata`, `mk48`) word die amptelike `moonbitlang/protobuf` en `@json` onder Native (Apple M2 Max) en Wasm-GC (moonrun release) vergelyk:

- Vergeleke met `moonbitlang/protobuf`: die geometriese gemiddelde deurset van serialisering vir beide teikens het met 16.5x toegeneem (Native 31.0x, Wasm-GC 8.8x), deserialisering met 10.8x toegeneem (Native 8.9x, Wasm-GC 13.0x), oorspronklike grootte met 57.5% verminder
- Vergeleke met `core/json`: die geometriese gemiddelde deurset van serialisering vir beide teikens het met 23.6x toegeneem (Native 33.1x, Wasm-GC 16.8x), deserialisering met 28.8x toegeneem (Native 26.7x, Wasm-GC 31.1x), oorspronklike grootte met 87.6% verminder

![Vergelyking van MoonBit se serialisering- en deserialiseringsdeurset (Native en Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Vergelyking van MoonBit se kodeervolume (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
