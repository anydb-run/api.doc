# captcha/bench

Voolavate valgusosakeste klõpsatava CAPTCHA genereerimise, osakeste renderdamise, WebP-animatsioonide kodeerimise ja klõpsatuse kontrollimise lõpp-lõpuni jõudluse baasikomplekt.

Põhiraamatukogu asub aadressil [captcha](https://github.com/anydb-run/api/tree/main/captcha), võrdlusnäitajad leiate põhiraamatukogu dokumentatsiooni jõudluse hindamise jaotisest.

## Käivitamine

Käivitage Native ja Wasm-GC lõpp-lõpuni baasitestid:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Käivitage MoonBiti ja Rusti lõpp-lõpuni võrdlusbaasid ning genereerige tulemused:

```bash
bun ./captcha/bench/script/run.js
```

Analüüsige kuumi funktsioone proovivõtu ja deassembleerimise tööriistadega:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Hindamiskategooriad

- Ülesande täielik genereerimine: kogu ajakulu, mis hõlmab paigutuse planeerimist, taevaliku valguse interpoleerimist, osakeste renderdamist ja WebP-animatsioonide kodeerimist
- Ainult osakeste renderdamine: isoleeritud statistika `targets` paigutuse ning iga kaadri osakeste ja tausta komposiidi ajakulu kohta
- Ainult sihtmärgi tuletamine: hindake puhta BLAKE3 ja WyRand koordinaatide tuletamise ajakulu
- Klõpsatuse kontrollimine: hindage salvestuskulu ja ringkujulise ala tabamuse kontrollimise ajakulu
