# captcha/bench

Isang end-to-end performance benchmark suite para sa pagbuo ng CAPTCHA gamit ang kumikinang na particle sa pamamagitan ng pag-click, particle rendering, WebP animation encoding, at pag-verify ng click.

Nasa [captcha](https://github.com/anydb-run/api/tree/main/captcha) ang pangunahing library; tingnan ang seksyon ng performance evaluation sa dokumentasyon ng pangunahing library para sa mga panukat na panghahambing.

## Paraan ng pagpapatakbo

Patakbuhin ang end-to-end benchmark test para sa Native at Wasm-GC:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Patakbuhin ang end-to-end comparison benchmark para sa MoonBit at Rust at i-generate ang mga resulta:

```bash
bun ./captcha/bench/script/run.js
```

Gamitin ang mga tool para sa sampling at disassembly upang suriin ang mga hot function:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Mga item sa pagsusuri

- Buong proseso ng pagbuo ng challenge: kabuuang oras na kinakailangan para sa layout planning, skylight interpolation, particle rendering, at WebP animation encoding
- Particle rendering lamang: hiwalay na pagtatala ng oras para sa `targets` layout at sa pagsasama ng particle at background sa bawat frame
- Pagkuha ng target lamang: pagsusuri sa oras na kinakailangan para sa pagbuo ng coordinate gamit ang purong BLAKE3 at WyRand
- Pag-verify ng click: pagsusuri sa pagkonsumo ng storage at oras na kinakailangan para sa pag-verify ng pagtugma sa bilog na domain
