# captcha/bench

Suită de benchmark end-to-end pentru generarea captcha-urilor de verificare prin clic cu particule luminoase, randarea particulelor, codificarea animațiilor WebP și verificarea clicurilor.

Biblioteca principală se află în [captcha](https://github.com/anydb-run/api/tree/main/captcha); indicatorii de comparație sunt disponibili în secțiunea de evaluare a performanței din documentația bibliotecii principale.

## Mod de rulare

Rulați testele de benchmark end-to-end pentru Native și Wasm-GC:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Rulați testele de benchmark comparative end-to-end pentru MoonBit și Rust și generați rezultatele:

```bash
bun ./captcha/bench/script/run.js
```

Utilizați instrumentele de eșantionare și dezasamblare pentru a analiza funcțiile critice:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Elemente evaluate

- Generarea completă a provocării: timpul total pentru planificarea layout-ului, interpolarea luminii ambientale, randarea particulelor și codificarea animațiilor WebP
- Doar randarea particulelor: statistici izolate pentru timpul de layout al `targets` și de compunere a particulelor și a fundalului pe fiecare cadru
- Doar derivarea țintelor: evaluarea timpului de derivare a coordonatelor exclusiv cu BLAKE3 și WyRand
- Verificarea clicului: evaluarea consumului de stocare și a timpului de verificare a potrivirii în zona circulară
