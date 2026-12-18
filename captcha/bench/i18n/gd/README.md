# captcha/bench

Suidseachan coileanaidh ceann-ri-ceann airson gineadh dearbhaidh briogaidh le pàirticlean solais, rèiteachadh pàirticlean, còdachadh beòthachaidh WebP agus dearbhadh briogaidh.

Tha a' phrìomh leabharlann aig [captcha](https://github.com/anydb-run/api/tree/main/captcha); faic earrann mion-sgrùdaidh coileanaidh ann an sgrìobhainnean a' phrìomh leabharlainn airson nam measaidhean coimeasachaidh.

## Dòighean ruith

Rith deuchainnean benchmark ceann-ri-ceann Native is Wasm-GC:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Rith benchmarkan coimeasachaidh ceann-ri-ceann MoonBit is Rust agus gineadh nan toraidhean:

```bash
bun ./captcha/bench/script/run.js
```

Cleachd innealan samplachaidh is dì-asmheasaidh gus na h-àrd-ghnìomhan a sgrùdadh:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Pròiseactan mion-sgrùdaidh

- Gineadh iomlan a' chùise: an t-àm iomlan a ghabhas planadh a' chumaidh, eadar-ghabhail solais nèamhaidh, rèiteachadh pàirticlean agus còdachadh beòthachaidh WebP
- Rèiteachadh pàirticlean a-mhàin: sgaradh is tomhas ùine a' chumaidh `targets` is co-chur gach frèam de phàirticlean is cùl-raon
- Mìneachadh nan targaid a-mhàin: measadh air ùine a ghabhas coordinatean a dhèanamh le BLAKE3 is WyRand a-mhàin
- Dearbhadh briogaidh: measadh air caitheamh stòrais is ùine a ghabhas dearbhadh bualadh raon-cearcail
