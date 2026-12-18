# captcha/bench

Sraith bhunlíne feidhmíochta end-to-end chun cáipthe cliceála cáithníní solais sruthaí a ghiniúint, cáithníní a léiriú, beochana WebP a chódú agus cliceáil a fhíoriú.

Tá an príomhleabharlann suite ag [captcha](https://github.com/anydb-run/api/tree/main/captcha); féach an caibidil maidir le measúnú feidhmíochta i ddoiciméadú an phríomhleabharlainne chun táscairí comparáide a fháil.

## Modhanna rith

Tástálacha bunlíne end-to-end Native agus Wasm-GC a rith:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Tástálacha bunlíne comparáide end-to-end MoonBit agus Rust a rith agus torthaí a ghiniúint:

```bash
bun ./captcha/bench/script/run.js
```

Uirlisí samplála agus frithchódaithe a úsáid chun feidhmeanna teasa a anailísiú:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Eilaíonn measúnaithe

- Giniúint iomlán an dúshláin: an t-am iomlán lena n-áirítear pleanáil leagan amach, idirghabháil solais spéire, léiriú cáithníní agus códú beochana WebP
- Léiriú cáithníní amháin: staitisticí ar leithligh don leagan amach `targets` agus don am a thógann sínéis na gcáithníní agus den chúlra gach fráma
- Díorthú sprioc amháin: meastóireacht ar an am a thógann díorthú comhordanáidí le BLAKE3 agus WyRand amháin
- Fíorú cliceáil: meastóireacht ar thomhaltas stórála agus ar an am a thógann fíorú buaillte ciorcail a dhéanamh
