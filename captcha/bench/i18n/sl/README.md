# captcha/bench

Celovita merilna orodja za končno-to-končno primerjavo zmogljivosti pri generiranju CAPTCHA-jev z izbiranjem svetlobnih delcev, upodabljanju delcev, kodiranju animacij v formatu WebP in preverjanju klikov.

Glavna knjižnica je v [captcha](https://github.com/anydb-run/api/tree/main/captcha), primerjalne kazalnike pa najdete v razdelku za ocenjevanje zmogljivosti v dokumentaciji glavne knjižnice.

## Način izvajanja

Izvedite končno-to-končna merilna testiranja za Native in Wasm-GC:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Izvedite končno-to-končno primerjalno merilno testiranje za MoonBit in Rust ter ustvarite rezultate:

```bash
bun ./captcha/bench/script/run.js
```

Z orodji za vzorčenje in razasemblo analizirajte najpogosteje klicane funkcije:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Predmeti ocenjevanja

- Celovito generiranje izziva: skupni čas, ki vključuje načrtovanje postavitve, interpolacijo okoljske svetlobe, upodabljanje delcev in kodiranje animacij v formatu WebP
- Samo upodabljanje delcev: izolirano beleženje časa za postavitev `targets` ter za sintezo delcev in ozadja pri vsakem sličiču
- Samo izpeljava ciljev: ocenitev časa za izpeljavo koordinat zgolj z BLAKE3 in WyRand
- Preverjanje klikov: ocenitev porabe pomnilnika in časa za preverjanje zadetkov v krožnem območju
