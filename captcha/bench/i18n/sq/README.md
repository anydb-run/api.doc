# captcha/bench

Suite përfunduar e matjeve të performancës për gjenerimin e CAPTCHA-së me klikim të grimcave me dritë rrjedhëse, renderimin e grimcave, kodimin e animacionit WebP dhe verifikimin e klikimit.

Biblioteka kryesore ndodhet te [captcha](https://github.com/anydb-run/api/tree/main/captcha), treguesit e krahasimit shihen në seksionin e vlerësimit të performancës në dokumentacionin e bibliotekës kryesore.

## Metoda e ekzekutimit

Ekshekuto matjet e përfunduar të performancës Native dhe Wasm-GC:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Ekshekuto matjet e përfunduar të krahasimit midis MoonBit dhe Rust dhe gjenero rezultatat:

```bash
bun ./captcha/bench/script/run.js
```

Përdorni mjete kampionimi dhe disasemble për të analizuar funksionet kryesore:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Projekti i vlerësimit

- Gjenerim i plotë i sfidës: koha totale që përfshin planifikimin e dizajnit, interpolimin e dritës së qiellit, renderimin e grimcave dhe kodimin e animacionit WebP
- Vetëm renderimi i grimcave: matje e izoluar e kohës për renditjen e `targets` dhe kompozimin e grimcave dhe sfondit për çdo kuadër
- Vetëm derivimi i objektivave: vlerësimi i kohës së derivimit të koordinatave me BLAKE3 dhe WyRand
- Verifikimi i klikimit: vlerësimi i kohës së konsumit të ruajtjes dhe verifikimit të goditjes në zonën rrethore
