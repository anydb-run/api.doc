# captcha/bench

Kompletná sada na benchmarkovanie výkonu od začiatku do konca pre generovanie overovacích kódov kliknutím pomocou časticových efektov, vykresľovanie častíc, kódovanie animácií vo formáte WebP a overovanie kliknutí.

Hlavná knižnica sa nachádza v priečinku [captcha](https://github.com/anydb-run/api/tree/main/captcha); ukazovatele porovnania nájdete v časti hodnotenia výkonu v dokumentácii hlavnej knižnice.

## Spôsob spustenia

Spustenie end-to-end benchmarkov pre Native a Wasm-GC:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Spustenie end-to-end porovnávacích benchmarkov pre MoonBit a Rust a vygenerovanie výsledkov:

```bash
bun ./captcha/bench/script/run.js
```

Analýza najviac využívaných funkcií pomocou nástrojov na vzorkovanie a disasembláciu:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Hodnotené položky

- Úplné generovanie výzvy: celkový čas potrebný na plánovanie rozloženia, interpoláciu okolitého osvetlenia, vykresľovanie častíc a kódovanie animácie vo formáte WebP
- Iba vykresľovanie častíc: izolované meranie času potrebného na rozloženie `targets` a na zostavenie častíc a pozadia v každom snímku
- Iba odvodzovanie cieľa: hodnotenie času potrebného na odvodenie súradníc pomocou čistých algoritmov BLAKE3 a WyRand
- Overenie kliknutia: hodnotenie spotreby úložiska a času potrebného na overenie zásahu do kruhovej oblasti
