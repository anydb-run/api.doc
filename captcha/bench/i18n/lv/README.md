# captcha/bench

Gaismas daļiņu klikšķu verifikācijas koda ģenerēšanas, daļiņu renderēšanas, WebP animācijas kodēšanas un klikšķu validācijas gala līmenī veiktspējas salīdzinājumu komplekts.

Galvenā bibliotēka atrodas [captcha](https://github.com/anydb-run/api/tree/main/captcha), salīdzināšanas rādītājus skatiet galvenās bibliotēkas dokumentācijas veiktspējas novērtēšanas nodaļā.

## Palaišanas veidi

Palaidiet Native un Wasm-GC gala līmenī veiktspējas pārbaudījumus:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Palaidiet MoonBit un Rust gala līmenī salīdzināšanas veiktspējas pārbaudījumus un ģenerējiet rezultātus:

```bash
bun ./captcha/bench/script/run.js
```

Izmantojiet paraugu ņemšanas un disasembla rīkus karsto funkciju analīzei:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Novērtējamie rādītāji

- Pilnīga izaicinājuma ģenerēšana: kopējais laiks, kas ietver izkārtojuma plānošanu, debess gaismas interpolāciju, daļiņu renderēšanu un WebP animācijas kodēšanu
- Tikai daļiņu renderēšana: izolēti mērīts `targets` izkārtojums un katras kadra daļiņu un fona kompozīcijas laiks
- Tikai mērķa atvasināšana: tīra BLAKE3 un WyRand koordinātu atvasināšanas laika novērtējums
- Klikšķu validācija: glabāšanas lietojuma un apaļa apgabala trāpījuma validācijas laika novērtējums
