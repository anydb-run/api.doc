# captcha/bench

End-to-end-prestasiebasiskit vir lopende ligdeeltjie-kaptchagerenering deur klikseleksie, deeltjierendering, WebP-animasiekodering en klikverifikasie.

Die kernbiblioteek is geleë by [captcha](https://github.com/anydb-run/api/tree/main/captcha); die vergelykingsmaatreëls word in die prestasie-evaluasieafdeling van die kernbiblioteek-dokumentasie beskryf.

## Uitvoeringsmetode

Voer die end-to-end-basistoetse vir Native en Wasm-GC uit:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Voer die end-to-end-vergelykingsbasistoetse vir MoonBit en Rust uit en genereer die resultate:

```bash
bun ./captcha/bench/script/run.js
```

Gebruik monsterneming- en disassemblasiehulpmiddels om hot-spot-funksies te ontleed:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Evaluasietake

- Volledige kaptchagerenering: die totale tyd wat uitlegbeplanning, hemellig-interpolasie, deeltjierendering en WebP-animasiekodering insluit
- Deeltjierendering alleen: isoleer en meet die tyd vir die `targets`-uitleg en die sintese van deeltjies en agtergrond per raam
- Doelafleiding alleen: evalueer die tyd vir koördinaatafleiding met suiwer BLAKE3 en WyRand
- Klikverifikasie: evalueer die geheueverbruik en die tyd vir trefverifikasie in die sirkelgebied
