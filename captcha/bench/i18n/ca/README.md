# captcha/bench

Paquet de referència de rendiment d'extrem a extrem per a la generació de captchas de partícules lluminoses de selecció per clic, el renderitzat de partícules, la codificació d'animacions WebP i la verificació de clics.

La biblioteca principal es troba a [captcha](https://github.com/anydb-run/api/tree/main/captcha); els indicadors comparatius es poden consultar a l'apartat d'avaluació de rendiment de la documentació de la biblioteca principal.

## Com executar-lo

Executar les proves de referència d'extrem a extrem de Native i Wasm-GC:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Executar les proves de referència comparatives d'extrem a extrem de MoonBit i Rust i generar-ne els resultats:

```bash
bun ./captcha/bench/script/run.js
```

Analitzar les funcions crítiques amb eines de mostreig i desassemblatge:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Elements avaluats

- Generació completa del repte: temps total que inclou la planificació del disseny, la interpolació de la llum ambiental, el renderitzat de partícules i la codificació d'animacions WebP
- Només renderitzat de partícules: aïllar i mesurar el temps necessari per al disseny de `targets` i per a la composició de partícules i fons en cada fotograma
- Només derivació d'objectius: avaluar el temps necessari per derivar coordenades amb BLAKE3 i WyRand
- Verificació de clics: avaluar el consum d'emmagatzematge i el temps de verificació d'encert dins del cercle
