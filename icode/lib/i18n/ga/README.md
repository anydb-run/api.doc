# icode/lib

Príomhleabharlann seicheamhúcháin agus dísheicheamhúcháin binéireacha cholúnaigh do MoonBit, dírithe ar dhá sprioc: Native (LLVM) agus Wasm-GC.

Aistrítear réimsí den chineál chéanna go colúin agus déantar iad a chomhbhrú, ag cothabháil cothromaíocht idir méid beag agus treoluas ard, agus ag coinneáil comhsheasmhacht phrótacail uirí ord-bheag leis an leagan Rust de `icode`.

## Meastóireacht ar fheidhmíocht

${ ./bench.md }

## Suiteáil agus samplaí úsáide

Suiteáil na spleáchais agus an uirlis ghiniúna cód:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

I `moon.pkg`, iompórtáil an rúnaimh (`#icode.*` baineann le spás ainmneacha uirlisí seachtracha MoonBit, gan aon rabhadh ón gcomhdhéanach):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Cuir an comhartha `#icode._` le struchtúr nó le heithne, rith `icode-gen` chun an cód códaithe/díchódaithe `*.icode.mbt` a ghiniúint, agus glaonnaigh é go díreach ina dhiaidh sin:

```moonbit
// Seicheamhú agus dísheicheamhú go díreach
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Athúsáid an chomhtharlaithe aschuir chun caitheamh cuimhne a laghdú
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Uasteorainn fhaid shaincheaptha don dísheicheamhú (chun cur i gcómhaoin le hearnáil mhífhreagrach mhailíseach)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Comhéadan príomhúla

- `encode`: Seicheamaigh luach a chomhlíonann `Encode` ina shruth beite ord-bheag cinntitheach
- `encode_with_out`: Athúsáid an chomhtharlaithe `Out` le haghaidh seicheamhúcháin
- `decode`: Dísheicheamaigh luach a chomhlíonann `Decode` ag baint úsáide as an uasteorainn réamhshocraithe; má theipeann, scaoiltear `IcodeError`
- `decode_with_limit`: Dísheicheamaigh ag baint úsáide as uasteorainn fhaid shaincheaptha do cholún
- `Out::new` / `Out::clear`: Cruthaigh agus athshocraigh comhtharlúin seicheamhúcháin in-athúsáid
- `IcodeError`: Anmach do earráidí dísheicheamhúcháin (lena n-áirítear sárú teorann, seicheamh mífhreagrach, teip ar fhíorú UTF-8, eochair dhúbailte, srl.)
