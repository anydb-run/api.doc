# icode/lib

MoonBit kjarnabókasafn fyrir dálkavið tvíundarseríun og afturseríun, ætlað bæði Native (LLVM) og Wasm-GC mörkvörpum.

Reitur af sömu tegund er endurskipulagður og þjappaður í dálka, sem þægjar á bæði lítilleika og mikla umferð, og heldur samræmi við litla-endanotkunarsamskiptareglur í Rust-útgáfu af `icode`.

## Afkastamælingar

${ ./bench.md }

## Dæmi um uppsetningu og notkun

Setjið upp háðan og kóðagerðartæki:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Fluttið keyrslutímann inn í `moon.pkg` (`#icode.*` tilheyrir nafnráði fyrir eiginleika ytri verkfæra í MoonBit og veldur engum viðvörunum frá þýðaranum):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Bætið `#icode._`-merkinu við strúktúr eða tölulista, keyrið `icode-gen` til að búa til kóðun- og afkóðunarkóða í `*.icode.mbt` og kallið hann beint:

```moonbit
// Beinn kóðun og afkóðun
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Endurnýting úttaksbúfurs til að draga úr minnisúthlutun
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Sérsniðin hámarkslengd afkóðunar (til að koma í veg fyrir illgjarnar óreglulegar inntökur)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Kjarnaviðmót

- `encode`: Röðar gildi sem uppfyllir `Encode` í ákveðna litla-endanotkunarbaitaflæði
- `encode_with_out`: Röðar með endurnýtingu á `Out`-búfur
- `decode`: Afkóðar gildi sem uppfyllir `Decode` með sjálfgefnu hámarki; kastar `IcodeError` við mistök
- `decode_with_limit`: Afkóðar með sérsniðnu hámarki fyrir dálkalengd
- `Out::new` / `Out::clear`: Búa til og endurstilla endurnýtanlegan kóðunarbúfur
- `IcodeError`: Upptalning fyrir afkóðunarmistök (inniheldur úr mörkum, ógildan kóðun, villu í UTF-8-greiningu, endurtekna lykla o.fl.)
