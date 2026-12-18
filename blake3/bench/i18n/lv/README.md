# blake3/bench

BLAKE3 kriptogrāfiskās hašēšanas un bloku apakškoku apvienošanas veiktspējas salīdzinājuma komplekts, kas mēra caurplūdi starp dažādiem mērķiem un salīdzina ar oficiālajām Rust bibliotēkām `blake3` un `b3_tree`.

Galvenā bibliotēka atrodas [blake3](https://github.com/anydb-run/api/tree/main/blake3), vispārīgie salīdzinājuma rīki — [bench](https://github.com/anydb-run/api/tree/main/bench).

## Darbināšana

Darbiniet izlaiduma (release) salīdzinājumu Native vai Wasm-GC vidē (izvade: JSON rādītāji):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Darbiniet Rust salīdzinājuma grupu un MoonBit visaptverošo salīdzinājumu starp mērķiem:

```bash
bun ./blake3/bench/script/run.js
```

Skatiet lokāli vai ģenerējiet salīdzinošas SVG diagrammas, kā arī darbiniet karsto punktu profilēšanu un WAT analīzi:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Salīdzinājuma rādītāji

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: `@blake3.hash` hašējuma caurplūds pie dažādiem ieejas apjomiem
- `hash_blocks_4m`: laiks, kas nepieciešams, lai `@blake3.hash_blocks` lielā slodzes blokā izvadītu visu apakšbloku hašus
- `merge_root`: laiks, kas nepieciešams, lai `@blake3.merge_root` veiktu Merkle koka apvienošanu apakšbloku hašējumu masīvam
