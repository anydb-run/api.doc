# blake3/bench

BLAKE3 ക്രിപ്റ്റോഗ്രാഫിക് ഹാഷിങ്ങിനും ബ്ലോക്ക്-സബ്‌ട്രീ സംയോജനത്തിനുമുള്ള പ്രകടന ബെഞ്ച്മാർക്ക് സ്യൂട്ട്; ക്രോസ്-ടാർഗെറ്റ് ത്രൂപുട്ട് അളക്കുകയും ഔദ്യോഗിക Rust `blake3`, `b3_tree` എന്നിവയുമായി താരതമ്യം നടത്തുകയും ചെയ്യുന്നു.

പ്രധാന ലൈബ്രറി [blake3](https://github.com/anydb-run/api/tree/main/blake3)-ൽ; സാമാന്യ ബെഞ്ച്മാർക്ക് ഉപകരണങ്ങൾ [bench](https://github.com/anydb-run/api/tree/main/bench)-ൽ കാണാം.

## പ്രവർത്തിപ്പിക്കുന്ന രീതി

Native അല്ലെങ്കിൽ Wasm-GC പരിസ്ഥിതിയിൽ release ബെഞ്ച്മാർക്ക് പ്രവർത്തിപ്പിക്കുക (JSON മെട്രിക്കുകൾ പുറത്തുവിടും):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Rust നിയന്ത്രണ സമൂഹവും MoonBit ക്രോസ്-ടാർഗെറ്റ് സമഗ്ര മൂല്യനിർണയവും പ്രവർത്തിപ്പിക്കുക:

```bash
bun ./blake3/bench/script/run.js
```

പ്രാദേശികമായി പ്രിവ്യൂ ചെയ്യുകയോ താരതമ്യ SVG ചാർട്ടുകൾ സൃഷ്ടിക്കുകയോ ചെയ്യുക; കൂടാതെ ഹോട്ട്‌സ്പോട്ട് സാമ്പ്ലിങ്ങും WAT വിശകലനവും പ്രവർത്തിപ്പിക്കുക:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## മൂല്യനിർണയ ഘടകങ്ങൾ

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: വ്യത്യസ്ത ഇൻപുട്ട് വലുപ്പങ്ങളിൽ `@blake3.hash`-ന്റെ ഏക ഡൈജസ്റ്റ് ത്രൂപുട്ട്
- `hash_blocks_4m`: വലിയ പേലോഡിൽ `@blake3.hash_blocks` എല്ലാ ഉപബ്ലോക്ക് ഹാഷുകളും പുറത്തുവിടാൻ എടുക്കുന്ന സമയം
- `merge_root`: ഉപബ്ലോക്ക് ഡൈജസ്റ്റ് അറേയിൽ `@blake3.merge_root` Merkle ട്രീ സംയോജനം നടത്താൻ എടുക്കുന്ന സമയം
