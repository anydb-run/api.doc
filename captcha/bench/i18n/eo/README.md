# captcha/bench

Fino-al-fina rendimenta referenca programaro por generado de validiga kodo per elektado de lumfluaj partikloj, partikla bildigo, kodado de WebP-animaĵoj kaj klaka kontrolado.

La ĉefa biblioteko troviĝas en [captcha](https://github.com/anydb-run/api/tree/main/captcha); la komparajn indikilojn vidu en la ĉapitro pri rendimenta taksado de la dokumentaro de la ĉefa biblioteko.

## Funkciigmaniero

Funkciigu la fino-al-finan referencan teston por Native kaj Wasm-GC:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Funkciigu la fino-al-finan komparan referencan teston inter MoonBit kaj Rust kaj generu la rezultojn:

```bash
bun ./captcha/bench/script/run.js
```

Uzu specimenigajn kaj malasemblajn ilojn por analizi la plej ŝarĝitajn funkciojn:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Taksataj eroj

- Plena generado de defio: la totala tempodaŭro kiu inkluzivas aranĝoplanadon, ĉielluman interpoladon, partiklan bildigon kaj kodadon de WebP-animaĵoj
- Nur partikla bildigo: izole kalkulu la tempodaŭron de la aranĝo `targets` kaj de la kunmetado de partikloj kaj fono en ĉiu kadro
- Nur celderivado: taksu la tempodaŭron de koordinata derivado per pura BLAKE3 kaj WyRand
- Klaka kontrolado: taksu la konsumon de memoro kaj la tempodaŭron de trafo-kontrolado en la cirkla regiono
