# blake3/bench

BLAKE3 sučka benchmarka za kriptografsko haširanje i spajanje podstabala po blokovima, mjeri protok između ciljeva te uspoređuje s službenim Rustovim `blake3` i `b3_tree`.

Glavna biblioteka nalazi se u [blake3](https://github.com/anydb-run/api/tree/main/blake3), a opći benchmark alat u [bench](https://github.com/anydb-run/api/tree/main/bench).

## Način pokretanja

Pokretanje release benchmarka u Native ili Wasm-GC okruženju (izlaz: JSON metrike):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Pokretanje Rustove kontrolne skupine i sveobuhvatne međuciljne procjene MoonBita:

```bash
bun ./blake3/bench/script/run.js
```

Lokalni predgled ili generiranje usporednog SVG grafikona, te pokretanje uzorkovanja vrućih točaka i WAT analize:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Stavke procjene

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: protok pojedinačnog sažetka `@blake3.hash` pri različitim veličinama ulaza
- `hash_blocks_4m`: vrijeme koje `@blake3.hash_blocks` treba za izlaz svih haševa podblokova na velikim opterećenjima
- `merge_root`: vrijeme koje `@blake3.merge_root` treba za spajanje Merkleova stabla na nizu sažetaka podblokova
