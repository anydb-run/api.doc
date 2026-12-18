# anydb/icode

MoonBitova knjižnica za stupčanu binarnu serializaciju i deserializaciju s dvostrukim ciljem Native (LLVM) i Wasm-GC, koja je bajt po bajt interoperabilna s Rustovom verzijom `icode` i JS-ovom verzijom `@i18n.site/icode` uz little-endian kabelski protokol.

Polja iste vrste pregrupirana su po stupcima, uz bitsku kompresiju, PFOR popravke iznimaka, segmentirani rječnik za nizove te v128 SIMD i skalarni kanali, čime se istovremeno postiže visok protok i mali kodni obujam.

## Instalacija i konfiguracija

U projekt dodajte runtime ovisnosti i instalirajte naredbeni alat za generiranje koda:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

U direktoriju paketa koji zahtijeva kodiranje i dekodiranje konfigurirajte `moon.pkg` (prostor imena atributa vanjskih alata MoonBit `#icode.*`; kompilator ne ispisuje nijedno upozorenje, nije potrebno isključiti nijedno):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Brzi početak

Na strukturu ili enumeraciju označite `#icode._` (ili zasebno `#icode.encode` / `#icode.decode`):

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

Pokrenite `icode-gen` kako biste u istom direktoriju generirali kod za kodiranje i dekodiranje `*.icode.mbt` (u CI načinu provjere upotrijebite `icode-gen --check`):

```bash
icode-gen
icode-gen --check
```

U poslovnom kodu izravno serializirajte ili deserializirajte:

```moonbit
// Izravno kodiranje i dekodiranje
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Ponovna uporaba izlaznog međuspremnikaradi smanjenje dodjele memorije
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Prilagođena gornja granica duljine dekodiranja (za zaštitu od zlonamjernih iskrivljenih ulaznih podataka)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Struktura modula

- `anydb/icode/lib`: temeljni runtime za stupčanu binarnu obradu (`Encode`, `Decode`, `Out`, `IcodeError` te SIMD-ovske i skalarni kompresijski dekoderi)
- `anydb/icode/ast`: biblioteka za parsiranje `#icode.*` sintakse i generiranje koda, temeljena na `moonbitlang/parser`
- `anydb/icode/icode-gen`: zasebni izvršni alat za generiranje koda `icode-gen` koji skenira izvorni kod i generira `*.icode.mbt`

## Procjena performansi

Na temelju četiriju skupova referentnih testova – `log`, `mesh`, `minecraft_savedata` i `mk48` – usporedba službenog `moonbitlang/protobuf` i `@json`a na Nativeu (Apple M2 Max) i Wasm-GC-u (moonrun release):

- Usporedba s `moonbitlang/protobuf`: geometrijski prosjek protoka serijalizacije za dva cilja povećan za 16,5× (Native 31,0×, Wasm-GC 8,8×), deserializacija za 10,8× (Native 8,9×, Wasm-GC 13,0×), izvorna veličina smanjena za 57,5 %
- Usporedba s `core/json`: geometrijski prosjek protoka serijalizacije za dva cilja povećan za 23,6× (Native 33,1×, Wasm-GC 16,8×), deserializacija za 28,8× (Native 26,7×, Wasm-GC 31,1×), izvorna veličina smanjena za 87,6 %

![Usporedba protoka serijalizacije i deserializacije u MoonBitu (Native i Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Usporedba kodnog obujma MoonBita (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
