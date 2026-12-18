# captcha/bench

End-to-end prestatiebenchmarkpakket voor de generatie van click-to-select captchas met stromende lichtdeeltjes, deeltjesrendering, WebP-animatiecodering en klikverificatie.

De kernbibliotheek bevindt zich in [captcha](https://github.com/anydb-run/api/tree/main/captcha). De vergelijkingsindicatoren staan in het hoofdstuk over prestatie-evaluatie in de documentatie van de kernbibliotheek.

## Uitvoeringswijze

Voer de end-to-end benchmarks voor Native en Wasm-GC uit:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Voer de end-to-end vergelijkingsbenchmark voor MoonBit en Rust uit en genereer de resultaten:

```bash
bun ./captcha/bench/script/run.js
```

Analyseer hotspotfuncties met behulp van sampling- en disassemblertools:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Evaluatieonderdelen

- Volledige uitdaging genereren: de totale tijd voor lay-outplanning, daglichtinterpolatie, deeltjesrendering en WebP-animatiecodering
- Alleen deeltjesrendering: geïsoleerde meting van de tijd voor de `targets`-lay-out en de compositie van deeltjes en achtergrond per frame
- Alleen doelfiguur-afleiding: evalueer de tijd voor coördinaatafleiding met puur BLAKE3 en WyRand
- Klikverificatie: evalueer het geheugengebruik en de tijd voor verificatie van treffers in het cirkelveld
