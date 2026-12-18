# captcha/bench

Komplett ytelsesbenchmarksett for end-to-end-generering av lyspartikkel-captcha ved klikk, partikkelrendering, WebP-animasjonskoding og klikkverifisering.

Kjernebiblioteket ligger i [captcha](https://github.com/anydb-run/api/tree/main/captcha). Sammenligningsindikatorer finnes i kapittelet om ytelsesvurdering i kjernebibliotekets dokumentasjon.

## Kjøremåte

Kjør end-to-end-benchmarktester for Native og Wasm-GC:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Kjør end-to-end-sammenligningsbenchmarker for MoonBit og Rust, og generer resultatene:

```bash
bun ./captcha/bench/script/run.js
```

Bruk sampling- og disassembleringsverktøy for å analysere hotte funksjoner:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Vurderingspunkter

- Fullstendig generering: Samlet tid for layoutplanlegging, himmellysinterpolasjon, partikkelrendering og WebP-animasjonskoding
- Bare partikkelrendering: Isolert måling av tid for `targets`-layout og syntese av partikler og bakgrunn per bilderamme
- Bare målutledning: Vurdering av tidsforbruk for koordinatutledning med kun BLAKE3 og WyRand
- Klikkverifisering: Vurdering av tidsforbruk for lagringsforbruk og treffverifisering i sirkelområdet
