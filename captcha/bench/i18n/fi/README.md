# captcha/bench

Valopartikkelipohjaisen napsautusvarmennuskoodin generoinnin, partikkelirenderöinnin, WebP-animaatioiden koodauksen ja napsautusvahvistuksen päästä päähän -suorituskykyvertailusarja.

Ydinkirjasto sijaitsee osoitteessa [captcha](https://github.com/anydb-run/api/tree/main/captcha). Vertailumittarit löytyvät ydinkirjaston dokumentaation suorituskykyarvioinnin luvusta.

## Käyttötapa

Suorita Native- ja Wasm-GC-päästä päähän -vertailutestit:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Suorita MoonBit- ja Rust-päästä päähän -vertailut ja luo tulokset:

```bash
bun ./captcha/bench/script/run.js
```

Analysoi kuormittuneita funktioita näytteenotto- ja disasemblytyökaluilla:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Arviointikohteet

- Haasteen täydellinen generointi: kokonaiskestoaika, joka kattaa asettelun suunnittelun, taivaanvalon interpoloinnin, partikkelirenderöinnin ja WebP-animaation koodauksen
- Pelkkä partikkelirenderöinti: eristetty mittaus `targets`-asettelun sekä kunkin ruudun partikkelien ja taustan yhdistämisen kestoista
- Pelkkä koordinaattien johtaminen: puhtaiden BLAKE3- ja WyRand-koordinaattien johtamisen kestojen arviointi
- Napsautusvalidointi: tallennuskulutuksen sekä ympyräalueen osumavahvistuksen kestojen arviointi
