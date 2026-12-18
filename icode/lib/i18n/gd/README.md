# icode/lib

Tha MoonBit na phrìomh leabharlann airson sreathachadh is ath-sreathachadh dàrnaich colbhach, airson an dà chinn-uidhe Native (LLVM) agus Wasm-GC.

Tha fieldean den aon sheòrsa air an ath-riarrangadh is an teannadh ann an colbhan, a' cothromachadh meud beag le toradh àrd, agus a' cumail ri pròtacal uèir òrdugh beag-endian a tha co-chòrdail ris an dreach Rust de `icode`.

## Deuchainn coileanaidh

${ ./bench.md }

## Eisimpleirean stàlaidh is cleachdaidh

Stàlaich na h-eisimeileachdan agus an inneal gineadh còd:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Ann am `moon.pkg`, toir a-steach an t-àm ruith (`#icode.*` a' buntainn ri spàs-ainm nan comasan innealan taobh a-muigh MoonBit, gun rabhaidhean bhon cho-dhèanamh):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Cuir comharra `#icode._` air struct no enum, ruith `icode-gen` gus còd còdachaidh is dhì-chòdachaidh `*.icode.mbt` a ghineadh, agus gairm e gu dìreach:

```moonbit
// Còdachadh is de-chòdachadh gu dìreach
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Ath-chleachd am bufer toraidh gus taigh-cruinneachaidh cuimhne a lùghdachadh
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Uachdar fad de-chòdachaidh a ghnàthachadh (gus cur an aghaidh ion-chur droch-rùnach no briste)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Eadar-aghaidhean prìomhach

- `encode`: Sreathachaidh e luach a tha a' coileanadh `Encode` gu sruth baithean dearbhaidh òrdugh beag-endian
- `encode_with_out`: Cleachdaidh e am bufer `Out` a-rithist airson sreathachadh
- `decode`: De-chòdaichidh e luach a tha a' coileanadh `Decode` leis an uachdar-sàbhailteachd àbhaisteach; ma dh'fhàilligeas e, cuiridh e `IcodeError` às
- `decode_with_limit`: De-chòdaichidh e le uachdar fad a ghnàthaichte airson nam colbhan
- `Out::new` / `Out::clear`: Cruthaich agus ath-shuidhich am bufer còdachaidh ath-chleachdte
- `IcodeError`: Enum airson mearachdan de-chòdachaidh (a' gabhail a-steach seachad air crìoch, còdachadh briste, fàilligeadh dearbhaidh UTF-8, ioma-chiùb, is eile)
