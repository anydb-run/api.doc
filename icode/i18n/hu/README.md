# anydb/icode

Egy MoonBit oszlopos bináris sorozatosítási és visszaalakítási könyvtára, amely Native (LLVM) és Wasm-GC dualis célt támogat, és byte-szinten interoperábilis kis végű rendszert használó Rust `icode` és JS `@i18n.site/icode` implementációkkal.

Az azonos típusú mezők oszlopokba rendezése bitkompresszióval, PFOR-rendellenesség-javítással, sztringszakaszonkénti szótárral és v128 SIMD-/skaláris csatornákkal, nagy áteresztőképesség és kis kódolási méret egyidejű elérésével.

## Telepítés és konfigurálás

Adja hozzá a futásidejű függőségeket a projekthez, és telepítse a kódgeneráló parancssori eszközt:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

A kódoláshoz és dekódoláshoz szükséges csomagkönyvtárban konfigurálja a `moon.pkg` fájlt (a MoonBit külső eszközattribútumok `#icode.*` névtérét használva; a fordító nulla figyelmeztetést ad, nem kell kikapcsolni semmilyen riasztást):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Gyors kezdés

A struktúrákon vagy enumeráción jelölje meg a `#icode._` attribútumot (vagy külön-külön a `#icode.encode` / `#icode.decode` attribútumot):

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

Futtassa az `icode-gen`-t az azonos könyvtárban lévő `*.icode.mbt` kódolási és visszaalakítási kódek generálásához (CI-ellenőrzési módban használja az `icode-gen --check` parancsot):

```bash
icode-gen
icode-gen --check
```

A szolgáltatási kódban közvetlenül sorozatosíthat vagy visszaalakíthat:

```moonbit
// Közvetlen kódolás és visszaalakítás
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// A kiadási puffer újrafelhasználása a memóriafoglalások csökkentéséhez
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Egyéni visszaalakítási hosszhatár (rosszindulatú, torzított bemenetek ellen)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Modulok felépítése

- `anydb/icode/lib`: az oszlopos bináris futtatóidő magja (`Encode`, `Decode`, `Out`, `IcodeError`, valamint a SIMD- és skaláris kompressziós visszaalakítók)
- `anydb/icode/ast`: a `moonbitlang/parser`-on alapuló `#icode.*` szintaxisfeldolgozó és kódgeneráló könyvtár
- `anydb/icode/icode-gen`: az önállóan futtatható `icode-gen` kódgeneráló eszköz, amely átkutatja a forráskódot és `*.icode.mbt` fájlokat generál

## Teljesítményértékelés

A `log`, `mesh`, `minecraft_savedata` és `mk48` négy benchmarkcsoport alapján a hivatalos `moonbitlang/protobuf` és `@json` megoldások összehasonlítása Native (Apple M2 Max) és Wasm-GC (moonrun release) környezetben:

- A `moonbitlang/protobuf`-hoz képest mindkét célplatformon a sorosítás geometriai átlag-átviteli teljesítménye 16,5-szoros javulást mutat (Native 31,0-szeres, Wasm-GC 8,8-szeres), a deszerializálásé 10,8-szoros javulást (Native 8,9-szeres, Wasm-GC 13,0-szeres); az eredeti méret 57,5%-kal csökkent.
- A `core/json`-hoz képest mindkét célplatformon a sorosítás geometriai átlag-átviteli teljesítménye 23,6-szoros javulást mutat (Native 33,1-szeres, Wasm-GC 16,8-szeres), a deszerializálásé 28,8-szoros javulást (Native 26,7-szeres, Wasm-GC 31,1-szeres); az eredeti méret 87,6%-kal csökkent.

![A MoonBit sorosítási és deszerializálási átviteli teljesítményének összehasonlítása (Native és Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit kódolási méret összehasonlítása (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
