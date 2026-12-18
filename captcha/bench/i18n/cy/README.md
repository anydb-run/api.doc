# captcha/bench

Set mesuredig perfformiad pen-drafft ar gyfer cynhyrchu codau dilysu clic-dewis partigeli golau llithro, cyflwyno partigeli, codio animeiddiadau WebP a gwirio cliciau.

Mae'r llyfrgell ganol yn [captcha](https://github.com/anydb-run/api/tree/main/captcha); gweler yr adran ar asesiad perfformiad yn ddogfennau'r llyfrgell ganol am y metrigau cymharu.

## Ffordd o redeg

Rhedeg prawf mesuredig pen-drafft Native a Wasm-GC:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Rhedeg mesuredig cymharol ben-drafft MoonBit a Rust a chynhyrchu canlyniadau:

```bash
bun ./captcha/bench/script/run.js
```

Defnyddio offer samplu a dadgodiad i ddadansoddi ffwythiannau poeth:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Eitemau asesiad

- Cynhyrchu her gyflawn: amser cyfan yn cynnwys planio llwythiant, rhyngosod golau awyr, cyflwyno partigeli a chodiad animeiddiadau WebP
- Cyflwyno partigeli yn unig: ystadegau ar wahân ar gyfer llwythiant `targets` ac amser cyfansoddi partigeli a'r cefndir ym mhob ffrâm
- Deilliad targed yn unig: asesu amser deilliad cyfesurynnau BLAKE3 a WyRand yn unig
- Gwirio cliciau: asesu defnydd storio ac amser gwirio taro ardal gylchol
