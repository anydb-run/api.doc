# blake3/bench

BLAKE3 криптографиялық хэштеуі мен блокталған ішкі ағаштарды біріктіру өнімділігінің бенчмарк жиынтығы; нысаналар арасындағы өткізу қабілетін өлшеп, ресми Rust `blake3` және `b3_tree` нұсқаларымен салыстырады.

Негізгі кітапхана [blake3](https://github.com/anydb-run/api/tree/main/blake3) бағытында орналасқан, ал жалпы мақсатты бенчмарк құралдары [bench](https://github.com/anydb-run/api/tree/main/bench) бағытында.

## Іске қосу тәсілі

Native немесе Wasm-GC аясында release режиміндегі бенчмаркты іске қосыңыз (JSON көрсеткіштерін шығарады):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Rust бақылау тобын және MoonBit нысаналары арасындағы кешенді бенчмаркты іске қосыңыз:

```bash
bun ./blake3/bench/script/run.js
```

Жергілікті алдын ала қарау немесе салыстырмалы SVG диаграммасын жасау, сонымен қатар қызу нүктелерін іріктеу және WAT талдауын жүргізу:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Өлшенетін тақырыптар

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: әртүрлі кіріс көлемдеріндегі `@blake3.hash` қызметінің бір жолғы хэш өткізу қабілеті
- `hash_blocks_4m`: `@blake3.hash_blocks` қызметінің үлкен көлемді деректерден барлық ішкі блоктардың хэштерін шығаруға кететін уақыты
- `merge_root`: `@blake3.merge_root` қызметінің ішкі блоктар хэштері массивіне Меркл ағашын біріктіру операциясын орындауға кететін уақыты
