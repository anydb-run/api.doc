# blake3/bench

BLAKE3 krüptograafilise haši ja plokkaluste alampuude ühendamise jõudluse võrdluskomplekt, mis mõõdab sihtplatvormidevahelist läbilaskevõimet ning võrdleb ametlike Rusti `blake3` ja `b3_tree` rakendustega.

Põhiraamatukogu asub aadressil [blake3](https://github.com/anydb-run/api/tree/main/blake3), universaalne võrdlustööriist asub aadressil [bench](https://github.com/anydb-run/api/tree/main/bench).

## Käivitamine

Käivitage release-võrdlus Native'is või Wasm-GC-is (väljund on JSON-mõõdikud):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Käivitage Rusti võrdlusgrupp ja MoonBiti sihtplatvormidevaheline terviklik hindamine:

```bash
bun ./blake3/bench/script/run.js
```

Eelvaadake kohapeal või genereerige võrdlev SVG-diagramm ning käivitage kuumakohaproovivõtt ja WAT-analüüs:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Hindamisprojektid

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: `@blake3.hash` ühekordse kokkuvõtte läbilaskevõime erineva sisendmahtu korral
- `hash_blocks_4m`: `@blake3.hash_blocks` suurte plokkidega kõigi alamblokkide hašide väljundamiseks kuluv aeg
- `merge_root`: `@blake3.merge_root` alamblokkide kokkuvõtete massiivi Merkle'ipuu ühendamiseks kuluv aeg
