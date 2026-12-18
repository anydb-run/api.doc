# captcha/bench

End-to-end-prestandabenchmarksut för CAPTCHA-generering med ljusflödespartiklar vid klick, partikelrendering, WebP-animationskodning samt klickverifiering.

Kärnbiblioteket finns i [captcha](https://github.com/anydb-run/api/tree/main/captcha). Jämförelseindikatorer finns i avsnittet om prestandautvärdering i kärnbibliotekets dokumentation.

## Körning

Kör end-to-end-prestandatester för Native och Wasm-GC:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Kör end-to-end-jämförelsebenchmarks för MoonBit och Rust och generera resultat:

```bash
bun ./captcha/bench/script/run.js
```

Analysera heta funktioner med samplings- och disassembleringsverktyg:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Utvärderingsmoment

- Fullständig utmaningsgenerering: Total tid för layoutplanering, himmelsljusinterpolation, partikelrendering och WebP-animationskodning
- Endast partikelrendering: Isolerad mätning av `targets`-layout samt sammansättning av partiklar och bakgrund per bildruta
- Endast målutledning: Utvärdera exekveringstid för ren BLAKE3- och WyRand-baserad koordinatderivning
- Klickverifiering: Utvärdera minnesförbrukning samt tid för verifiering av träffar inom cirkelområden
