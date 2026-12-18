# captcha/bench

Eit ende-til-ende ytingsbenchmark-sett for generering av klikkbaserte CAPTCHA-ar med straumande partiklar, partikkelrendering, WebP-animasjonskoding og klikkverifisering.

Kjernebiblioteket ligg i [captcha](https://github.com/anydb-run/api/tree/main/captcha), og samanlikningsmåla finn du i kapittelet om ytingsvurdering i dokumentasjonen til kjernebiblioteket.

## Køyremåtar

Køyr ende-til-ende-benchmarkar for Native og Wasm-GC:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Køyr ende-til-ende-samanlikningsbenchmarkar for MoonBit og Rust og generer resultata:

```bash
bun ./captcha/bench/script/run.js
```

Bruk sampling- og disassembleringsverktøy til å analysere heite funksjonar:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Evalueringspunkt

- Fullstendig generering av utfordringa: omfattar total tid for layoutplanlegging, himmellysinterpolering, partikkelrendering og WebP-animasjonskoding
- Berre partikkelrendering: isolert statistikk for `targets`-oppsett og tida for partikkel- og bakgrunnssamansetting per biletrute
- Berre målavleiing: vurder tida for rein BLAKE3- og WyRand-koordinatavleiing
- Klikkverifisering: vurder lagringsforbruk og tid for verifisering av treff i sirkelområdet
