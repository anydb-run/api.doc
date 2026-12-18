# blake3/bench

ឈុតកំណត់ស្តង់ដារប្រសិទ្ធភាពនៃការហាសគ្រីបតូក្រាហ្វិក BLAKE3 និងការរួមបញ្ចូលដើមឈើរងតាមបំណែក វាស់ថមពហ្យភាពឆ្លងគោលដៅ និងធៀបជាមួយ `blake3` ផ្លូវការរបស់ Rust ព្រមទាំង `b3_tree`។

បណ្ណាល័យគ្រឹះស្ថានស្ថិតនៅ [blake3](https://github.com/anydb-run/api/tree/main/blake3) ឧបករណ៍កំណត់ស្តង់ដារទូទៅមើលនៅ [bench](https://github.com/anydb-run/api/tree/main/bench)។

## របៀបដំណើរការ

ដំណើរការកំណត់ស្តង់ដារ release ក្រោម Native ឬ Wasm-GC (បញ្ចេញសូចនាករ JSON)៖

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

ដំណើរការក្រុមប្រៀបធៀប Rust និងការវាយតម្លៃសរុបឆ្លងគោលដៅ MoonBit៖

```bash
bun ./blake3/bench/script/run.js
```

មើលជាមុននៅក្នុងម៉ាស៊ីន ឬបង្កើតក្រាប SVG ប្រៀបធៀប ព្រមទាំងដំណើរការការយកសំណាកចំណុចក្តៅ និងវិភាគ WAT៖

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## ក្របខ័ណ្ឌវាយតម្លៃ

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`៖ ថមពហ្យភាពសង្ខេបមួយដងរបស់ `@blake3.hash` ក្នុងទំហំទិន្នន័យបញ្ចូលផ្សេងៗ
- `hash_blocks_4m`៖ រយៈពេលដែល `@blake3.hash_blocks` ប្រើសម្រាប់បញ្ចេញហាសរបស់បំណែករងទាំងអស់លើបន្ទុកទិន្នន័យធំ
- `merge_root`៖ រយៈពេលដែល `@blake3.merge_root` ប្រើសម្រាប់រួមបញ្ចូលស្ពាយសង្ខេបរបស់បំណែករងជាដើមឈើ Merkle
