# captcha/bench

Kompletni performansni benchmark za generiranje CAPTCHA-e odabirom čestica svjetlosti, renderiranje čestica, kodiranje WebP animacija i provjeru klikova.

Glavna biblioteka nalazi se u [captcha](https://github.com/anydb-run/api/tree/main/captcha), a usporedne pokazatelje potražite u odjeljku o procjeni performansi u dokumentaciji glavne biblioteke.

## Način pokretanja

Pokretanje krajnjih do krajnjih benchmark testova za Native i Wasm-GC:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Pokretanje krajnjih do krajnjih usporednih benchmark testova za MoonBit i Rust te generiranje rezultata:

```bash
bun ./captcha/bench/script/run.js
```

Analiza najčešće izvršavanih funkcija alatima za uzorkovanje i deasembliranje:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Ocjenski projekti

- Izazov potpunog generiranja: ukupno vrijeme potrebno za planiranje rasporeda, interpolaciju ambijentalne svjetlosti, renderiranje čestica i kodiranje WebP animacije
- Samo renderiranje čestica: zasebno bilježenje vremena potrebnog za raspored `targets` te za sastavljanje čestica i pozadine u svakom okviru
- Samo izvođenje ciljeva: procjena vremena potrebnog za izvođenje koordinata isključivo pomoću BLAKE3 i WyRand
- Provjera klika: procjena potrošnje memorije i vremena potrebnog za provjeru pogotka kružnog područja
