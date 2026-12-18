# captcha/bench

Et end-to-end-ydeevnebenchmarkssæt til generering af captcha'er med lyspartikler ved klik, partikelrendering, WebP-animationskodning og klikverifikation.

Kernebiblioteket findes i [captcha](https://github.com/anydb-run/api/tree/main/captcha). Sammenligningsmålene fremgår af afsnittet om ydeevneevaluering i kernebibliotekets dokumentation.

## Køringsmetode

Kør end-to-end-benchmarktestene for Native og Wasm-GC:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Kør end-to-end-sammenligningsbenchmarkene for MoonBit og Rust, og generer resultaterne:

```bash
bun ./captcha/bench/script/run.js
```

Analyser hot functions med sampling- og disassembleringsværktøjer:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Evalueringspunkter

- Fuld generering: Samlet tid til layoutplanlægning, himmellysinterpolering, partikelrendering og WebP-animationskodning
- Kun partikelrendering: Isolerede målinger af tiden til `targets`-layout samt sammensætning af partikler og baggrund for hver frame
- Kun målstedsudledning: Evaluering af tiden til koordinatudledning med udelukkende BLAKE3 og WyRand
- Klikverifikation: Evaluering af lagringsforbrug og tid til verifikation af træfsikkerhed i cirkelområdet
