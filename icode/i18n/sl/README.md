# anydb/icode

MoonBit knjižnica za stolpčno binarno serializacijo in deserializacijo, namenjena ciljema Native (LLVM) in Wasm-GC, ki ohranja bajtno interoperabilnost little-endian žičnega protokola z različico `icode` za Rust in `@i18n.site/icode` za JS.

Polja iste vrste se preoblikujejo po stolpcih, v kombinaciji z bitnim stiskanjem, PFOR popravkom izjem, segmentiranim slovarjem nizov ter v128 SIMD / skalarnimi kanali, kar zagotavlja visoko prepustnost in majhno kodo.

## Namestitev in konfiguracija

V projekt dodajte odvisnosti ob delovanju in namestite ukazno orodje za generiranje kode:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

V imenikih paketov, ki zahtevajo kodiranje in dekodiranje, konfigurirajte `moon.pkg` (z uporabo prostora imen lastnosti zunanjih orodij MoonBit `#icode.*`, brez opozoril prevajalnika, ni treba izklopiti nobenega opozorila):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Hitri začetek

Na strukturo ali enumeracijo nanašajte oznako `#icode._` (ali ločeno `#icode.encode` / `#icode.decode`):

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

Zaženite `icode-gen` za generiranje kode za kodiranje in dekodiranje `*.icode.mbt` v istem imeniku (v načinu preverjanja CI uporabite `icode-gen --check`):

```bash
icode-gen
icode-gen --check
```

V poslovnem kodu neposredno serializirajte ali deserializirajte:

```moonbit
// Neposredno kodiranje in dekodiranje
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Ponovna uporaba izhodnega medpomnilnika zmanjša alokacije pomnilnika
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Lastna zgornja meja dolžine dekodiranja (zaščita pred zlonamerno nepravilno vhodno podatkovno strukturo)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Zgradba modulov

- `anydb/icode/lib`: jedrni del za stolpčno binarno obdelavo (`Encode`, `Decode`, `Out`, `IcodeError`, SIMD in skalarne stiskalne dekodirne enote)
- `anydb/icode/ast`: knjižnica za razčlenjevanje sintakse in generiranje kode `#icode.*` na podlagi `moonbitlang/parser`
- `anydb/icode/icode-gen`: samostojno izvajalno orodje za generiranje kode `icode-gen`, ki pregleda izvorno kodo in ustvari `*.icode.mbt`

## Meritve zmogljivosti

Na podlagi štirih referenčnih naborov `log`, `mesh`, `minecraft_savedata` in `mk48` v okoljih Native (Apple M2 Max) in Wasm-GC (moonrun release) primerjava uradnega `moonbitlang/protobuf` s `@json`:

- V primerjavi z `moonbitlang/protobuf`: geometrijska povprečja pretoka serializacije za obe ciljni okolji se povečajo za 16,5-krat (Native 31,0-krat, Wasm-GC 8,8-krat), deserializacija za 10,8-krat (Native 8,9-krat, Wasm-GC 13,0-krat), izvirna velikost se zmanjša za 57,5 %
- V primerjavi z `core/json`: geometrijska povprečja pretoka serializacije za obe ciljni okolji se povečajo za 23,6-krat (Native 33,1-krat, Wasm-GC 16,8-krat), deserializacija za 28,8-krat (Native 26,7-krat, Wasm-GC 31,1-krat), izvirna velikost se zmanjša za 87,6 %

![Primerjava pretoka serializacije in deserializacije v MoonBit (Native in Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Primerjava velikosti kode v MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
