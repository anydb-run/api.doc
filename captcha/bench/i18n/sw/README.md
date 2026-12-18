# captcha/bench

Kikoa cha vipimo vya utendaji mwisho-hadi-mwisho cha kuzalisha uthibitisho wa kuchagua chembechembe za mwanga, urendishaji wa chembechembe, uwekaji msimbo wa uhuishaji wa WebP na uthibitishaji wa kubofya.

Maktaba kuu iko katika [captcha](https://github.com/anydb-run/api/tree/main/captcha); viashiria vya ulinganisho vinapatikana katika sehemu ya tathmini ya utendaji katika hati za maktaba kuu.

## Jinsi ya kuendesha

Endesha majaribio ya vipimo vya mwisho-hadi-mwisho ya Native na Wasm-GC:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Endesha ulinganisho wa vipimo vya mwisho-hadi-mwisho kati ya MoonBit na Rust na utoe matokeo:

```bash
bun ./captcha/bench/script/run.js
```

Tumia zana za sampuli na za kufuruta msimbo ili kuchanganua vitendaji vinavyotumika sana:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Vipimo vya tathmini

- Uzalishaji kamili wa changamoto: muda wa jumla unaohitajika kwa upangaji mpangilio, usawa wa mwanga wa anga, urendishaji wa chembechembe na uwekaji msimbo wa uhuishaji wa WebP
- Urendishaji wa chembechembe pekee: kipimo cha kipekee cha mpangilio wa `targets` na muda wa muunganisho wa chembechembe na mandhari kwa fremu kila moja
- Utoaji wa malengo pekee: tathmini muda wa kutoa viwianishi kwa kutumia BLAKE3 na WyRand pekee
- Uthibitishaji wa kubofya: tathmini matumizi ya hifadhi na muda wa kuthibitisha kugonga eneo la duara
