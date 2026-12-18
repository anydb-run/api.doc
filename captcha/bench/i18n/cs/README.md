# captcha/bench

Sada end-to-end benchmarků výkonu pro generování CAPTCHA s interaktivními proudícími částicemi, vykreslování částic, kódování animací WebP a ověřování kliknutí.

Hlavní knihovna se nachází v [captcha](https://github.com/anydb-run/api/tree/main/captcha); srovnávací metriky naleznete v kapitole o hodnocení výkonu v dokumentaci hlavní knihovny.

## Spuštění

Spuštění end-to-end benchmarků pro Native a Wasm-GC:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Spuštění end-to-end srovnávacích benchmarků MoonBit a Rust a vygenerování výsledků:

```bash
bun ./captcha/bench/script/run.js
```

Analýza často vyvolávaných funkcí pomocí nástrojů pro vzorkování a disasemblaci:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Hodnocené položky

- Úplné generování výzvy: celková doba zahrnující plánování rozvržení, interpolaci oblokového osvětlení, vykreslování částic a kódování animace WebP
- Pouze vykreslování částic: izolované měření času rozvržení `targets` a složení částic s pozadím u každého snímku
- Pouze odvození cíle: vyhodnocení času odvození souřadnic čistým BLAKE3 a WyRand
- Ověření kliknutí: vyhodnocení spotřeby úložiště a času ověření zásahu do kruhové oblasti
