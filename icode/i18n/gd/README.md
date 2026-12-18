# anydb/icode

Leabharlann MoonBit airson sreathachadh is dì-sreathachadh dàta bhinreach colbhach, airson an dà chuid amas Native (LLVM) agus Wasm-GC; tha i a' cumail pròtacal-sreath beagan-endian, bait air bhait, le `icode` ann an Rust agus `@i18n.site/icode` ann an JS.

Thathar a' cur raointean den aon sheòrsa air ath-riarrangachadh a rèir colbhan, a' cur an còmhla cumhachd bhìosan, ceartachadh PFOR airson exception, facaireachd roinneadh sreangan agus sianalan v128 SIMD / scalarach, gus toradh àrd agus meud còdachaidh ìosal a choileanadh.

## Stàladh agus rèiteachadh

Cuir na brìogan ruith-ùine ris a' phròiseact agus stàlaich an t-inneal-linne-taidhne airson còd a ghineadh:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Ann am pasgan far a bheil còdachadh is de-chòdachadh a dhìth, rèitich `moon.pkg` (le raon-ainm atributean inneil bhon taobh a-muigh MoonBit `#icode.*`; gun rabhadh bhon co-dhèantair, chan eil feum air aon rabhadh a chur dheth):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Tòiseachadh luath

Cuir comharra `#icode._` air struct no enum (no comharra fa leth `#icode.encode` / `#icode.decode`):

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

Ruith `icode-gen` gus còd còdachaidh is dì-chòdachaidh `*.icode.mbt` a ghineadh san aon phasgan (cleachd `icode-gen --check` airson modh dearbhaidh CI):

```bash
icode-gen
icode-gen --check
```

Sreathaich no dì-sreathaich gu dìreach ann am còd gnìomhachais:

```moonbit
// Còdachadh is dì-chòdachadh dìreach
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Ath-chleachd bufar toraidh gus sgaradh cuimhne a lùghdachadh
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Uachdar gnàthaichte air fad an dì-chòdachaidh (gus cur an aghaidh inntrigidhean droch-rùnach neo-riaghailteach)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Com-pàirtean nan modalan

- `anydb/icode/lib`: an t-àrainneachd ruith bhinreach colbhach bhunaiteach (`Encode`, `Decode`, `Out`, `IcodeError`, agus dì-chòdaichean cumhachaidh SIMD is scalarach)
- `anydb/icode/ast`: leabharlann parsaidh sintacs `#icode.*` is gineadair còd, stèidhichte air `moonbitlang/parser`
- `anydb/icode/icode-gen`: inneal neo-eisimeileach so-ruigsinneach `icode-gen` airson còd a ghineadh, a scanas an còd tùsail agus a ghineas `*.icode.mbt`

## Mion-sgrùdadh coileanaidh

Stèidhichte air na ceithir seataichean bun-stèidh `log`, `mesh`, `minecraft_savedata` agus `mk48`, thèid coimeas a dhèanamh fo Native (Apple M2 Max) agus Wasm-GC (moonrun release) an aghaidh `moonbitlang/protobuf` is `@json` oifigeil:

- An coimeas ri `moonbitlang/protobuf`: meadhan-geòmatrach a' bhuain sèididh airson dà chinn-uidhe air fàs 16.5x (Native 31.0x, Wasm-GC 8.8x), de-shèididh air fàs 10.8x (Native 8.9x, Wasm-GC 13.0x), tomhas tùsail air lùghdachadh 57.5%
- An coimeas ri `core/json`: meadhan-geòmatrach a' bhuain sèididh airson dà chinn-uidhe air fàs 23.6x (Native 33.1x, Wasm-GC 16.8x), de-shèididh air fàs 28.8x (Native 26.7x, Wasm-GC 31.1x), tomhas tùsail air lùghdachadh 87.6%

![Coimeas buain sèididh is de-shèididh MoonBit (Native agus Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Coimeas meud còdachaidh MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
