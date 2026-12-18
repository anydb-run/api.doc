# captcha/bench

Afköstsmælikvarðasúta fyrir end-to-end framleiðslu ljóseinda-vottunar með smellivali, eindasýningu, WebP-hreyfimyndakóðun og smellavottun.

Kjarnabókasafnið er í [captcha](https://github.com/anydb-run/api/tree/main/captcha), samanburðarmælikvarðir má finna í kaflanum um afköstamat í skjölum kjarnabókasafnsins.

## Framkvæmd

Keyrðu end-to-end afköstsmælingar fyrir Native og Wasm-GC:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Keyrðu end-to-end samanburðarmælingar fyrir MoonBit og Rust og búðu til niðurstöður:

```bash
bun ./captcha/bench/script/run.js
```

Notaðu sýnatökutól og niðurritunartól til að greina heita virkni:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Matsefni

- Heildarframleiðsla vandas: samanlagður tími sem nær yfir skipulagningu, himinljósmilligjöf, eindasýningu og WebP-hreyfimyndakóðun
- Aðeins eindasýning: aðskilin mæling á `targets`-skipulagningu og sáttunartíma einda og bakgrunnar á hverjum rammu
- Aðeins afleiðsla marka: metið tíma hnitastærðaafleiðslu með hreinu BLAKE3 og WyRand
- Smellavottun: metið geymslunotkun og sannreytingartíma höggva á hringlaga svæði
