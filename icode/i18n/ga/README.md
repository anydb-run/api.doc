# anydb/icode

Leabharlann sraitheoidí agus dhíslabhroidh binéar colúnaí do MoonBit, atá dírithe ar dhá sprioc — Native (LLVM) agus Wasm-GC — a choinníonn comhréire gach-bitéar le heangail `icode` i Rust agus `@i18n.site/icode` i JS de réir phríotacail sreinge an chláir-bheag.

Ath-eagraítear réimsí comhchosúla de réir colúin, i gcomhcheangal le gntú bítí, leathnú eisceirteil PFOR, foclóir roinnte saorsnach, agus canálacha v128 SIMD / scálacha, chun soláthar ard a chothromú le meáchan íseal encodaithe.

## Cuiteáil agus Socruithe

Cuir bríomha rúnamaire san áireamh sa phrójicet agus suiteáil an uirlis chomhairle-líne do giniúint chód:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Sa phaschlann a bhfuil gá le dédhíchódú agus códú, coigeartaigh `moon.pkg` (bain úsáid as spás ainmneacha uirlisí seachtracha MoonBit `#icode.*`; níl aon rabhadh ón gcomhdhéanóir, ní gá aon rabhadh a dhíchumasú):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Tús Tapa

Cuir `#icode._` ar struchtúr nó ar eilimint (nó cuir `#icode.encode` / `#icode.decode` ar leith):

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

Rith `icode-gen` chun cód chomhréireachta/díchomhréireachta `*.icode.mbt` a ghiniúint sa chódéiréacht chéanna (úsáid `icode-gen --check` i móid anailíse CI):

```bash
icode-gen
icode-gen --check
```

Comhréireáil nó dhíchomhréireáil go díreach sa chód gnó:

```moonbit
// Cóideáil agus díchóideáil go díreach
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Athséanú an bhuaflár amach chun alocáil chuimhne a laghdú
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// An uasteoradh inbhunaithe ar fhad na díchódaithe (i gcoinne ionchuir neamhréidigh drochréimeacha)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Crioheas na modúile

- `anydb/icode/lib`: Núicléas rithaima bhíneach colúineach (`Encode`, `Decode`, `Out`, `IcodeError`, comhbhrú-díchóduithe SIMD agus scalair)
- `anydb/icode/ast`: leabharlann do pharsáil chomhréire `#icode.*` agus gineadh cód, bunaithe ar `moonbitlang/parser`
- `anydb/icode/icode-gen`: Uirlis giniúna cód neamhspleachtach in-rinneach `icode-gen`, a sheanmhaicheann an foinsechód agus a ghineann `*.icode.mbt`

## Meiteoireachtaí feabhsaíochta

Bunaithe ar cheithre ghrúpa meiteor (`log`, `mesh`, `minecraft_savedata`, `mk48`), déantar comparáid idir `moonbitlang/protobuf` oifigiúil agus `@json` faoi Native (Apple M2 Max) agus faoi Wasm-GC (moonrun release):

- I gcomparáid le `moonbitlang/protobuf`: méadaítear an t-iompar meán-geoiméadrach sraitheála ar an dá sprioc 16.5x (31.0x ar Native, 8.8x ar Wasm-GC), agus méadaítear an díshraitheáil 10.8x (8.9x ar Native, 13.0x ar Wasm-GC); laghdaítear an toise bhunaidh 57.5%
- I gcomparáid le `core/json`: méadaítear an t-iompar meán-geoiméadrach sraitheála ar an dá sprioc 23.6x (33.1x ar Native, 16.8x ar Wasm-GC), agus méadaítear an díshraitheáil 28.8x (26.7x ar Native, 31.1x ar Wasm-GC); laghdaítear an toise bhunaidh 87.6%

![Comparáid idir iompar sraitheála agus díshraitheála MoonBit (Native agus Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Comparáid mhéid chódála MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
