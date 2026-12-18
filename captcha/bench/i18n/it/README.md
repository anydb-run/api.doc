# captcha/bench

Suite di benchmark delle prestazioni end-to-end per la generazione di CAPTCHA a particelle luminose con selezione a clic, il rendering delle particelle, la codifica di animazioni WebP e la verifica dei clic.

La libreria principale si trova in [captcha](https://github.com/anydb-run/api/tree/main/captcha); per gli indicatori di confronto, consultare la sezione di valutazione delle prestazioni nella documentazione della libreria principale.

## Modalità di esecuzione

Esecuzione dei benchmark end-to-end per Native e Wasm-GC:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Esecuzione del benchmark comparativo end-to-end tra MoonBit e Rust con generazione dei risultati:

```bash
bun ./captcha/bench/script/run.js
```

Analisi delle funzioni critiche tramite strumenti di campionamento e disassemblaggio:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Voci di valutazione

- Generazione completa della sfida: tempo totale che include la pianificazione del layout, l'interpolazione della luce di cielo, il rendering delle particelle e la codifica dell'animazione WebP
- Solo rendering delle particelle: misurazione isolata del tempo per il layout `targets` e la composizione di particelle e sfondo per ogni frame
- Solo derivazione degli obiettivi: valutazione del tempo di derivazione delle coordinate tramite BLAKE3 e WyRand puri
- Verifica dei clic: valutazione del consumo di memoria e del tempo di verifica del match con il dominio circolare
