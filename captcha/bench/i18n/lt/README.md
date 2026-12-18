# captcha/bench

Šviesos srauto dalelių paspaudimų CAPTCHA generavimo, dalelių atvaizdavimo, WebP animacijų kodavimo ir paspaudimų patikrinimo galinių galų našumo etaloninių testų rinkinys.

Pagrindinė biblioteka yra [captcha](https://github.com/anydb-run/api/tree/main/captcha), palyginimo rodikliai – pagrindinės bibliotekos dokumentacijos našumo vertinimo skyriuje.

## Paleidimo būdai

Paleiskite galinių galų etaloninius testus Native ir Wasm-GC:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Paleiskite galinių galų MoonBit ir Rust palyginamąsias etalonines sistemas ir sugeneruokite rezultatus:

```bash
bun ./captcha/bench/script/run.js
```

Naudokite ėminių ėmimo ir disassemblavimo įrankius karštosioms funkcijoms analizuoti:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Vertinimo elementai

- Visiškas iššūkio generavimas: bendra trukmė, apimanti išplanavimo planavimą, aplinkos šviesos interpoliaciją, dalelių atvaizdavimą ir WebP animacijų kodavimą
- Tik dalelių atvaizdavimas: atskirai apskaičiuojamas `targets` išplanavimas bei kiekvieno kadro dalelių ir fono suderinimo trukmė
- Tik tikslo išvedimas: įvertinamas grynojo BLAKE3 ir WyRand koordinačių generavimo trukmė
- Paspaudimų patikrinimas: įvertinamas saugyklos naudojimas ir apskritinės srities pataikymo patikrinimo trukmė
