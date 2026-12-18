# captcha/bench

Argi-partikulen bidezko klik-hautaketa egiaztapen-kodeen sortzearen, partikulen renderizazioaren, WebP animazioen kodetzearen eta kliken egiaztapenaren muturretik muturrerako errendimendu-oinarrizko neurketa-multzoa.

Liburutegi nagusia [captcha](https://github.com/anydb-run/api/tree/main/captcha) bidean kokatzen da; konparazio-indizeak liburutegi nagusiaren dokumentazioko errendimendu-ebaluazioaren atalean ikus daitezke.

## Exekuzio-modua

Exekutatu Native eta Wasm-GC muturretik muturrerako oinarrizko probak:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Exekutatu MoonBit eta Rust muturretik muturrerako konparazio-oinarrizko probak eta sortu emaitzak:

```bash
bun ./captcha/bench/script/run.js
```

Analizatu funtzio beroak laginketa- eta desasembla-tresnen bidez:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Ebaluazio-proiektuak

- Sortze-erronka osoa: diseinu-plangintza, zeru-argiaren interpolazioa, partikulen renderizazioa eta WebP animazioen kodetzea barne hartzen dituen denbora osoa
- Partikulen renderizazioa soilik: bereizita zenbatu `targets` diseinuaren eta fotograma bakoitzeko partikulen eta atzealdearen konposizioaren denbora
- Helburuaren dedukzioa soilik: ebaluatu BLAKE3 eta WyRand bidezko koordinatu-deribazioaren denbora
- Kliken egiaztapena: ebaluatu biltegiratze-kontsumoaren eta zirkulu-eremuko ukituaren egiaztapenaren denbora
