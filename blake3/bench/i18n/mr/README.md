# blake3/bench

BLAKE3 क्रिप्टोग्राफिक हॅशिंग आणि ब्लॉक-सबट्री मर्जिंग कार्यक्षमता बेंचमार्क संच; विविध टार्गेट्सवरील थ्रूपुट मोजून अधिकृत Rust `blake3` आणि `b3_tree` शी तुलनात्मक मूल्यांकन करतो.

मुख्य लायब्ररी [blake3](https://github.com/anydb-run/api/tree/main/blake3) मध्ये आहे; सामान्य बेंचमार्क साधन [bench](https://github.com/anydb-run/api/tree/main/bench) मध्ये पहा.

## चालवण्याची पद्धत

Native किंवा Wasm-GC खाली release बेंचमार्क चालवा (JSON मेट्रिक्स आउटपुट)：

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Rust नियंत्रण गट आणि MoonBit चे बहु-टार्गेट संपूर्ण मूल्यांकन चालवा：

```bash
bun ./blake3/bench/script/run.js
```

स्थानिक पूर्वप्रदर्शन किंवा तुलनात्मक SVG आलेख तयार करा, तसेच हॉटस्पॉट सॅम्पलिंग आणि WAT विश्लेषण चालवा：

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## मूल्यांकन प्रकल्प

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`：विविध इनपुट आकारांखाली `@blake3.hash` च्या एकक सारांशाचे थ्रूपुट
- `hash_blocks_4m`：मोठ्या ब्लॉक पेलोडवर `@blake3.hash_blocks` द्वारे सर्व सब्लॉक हॅशेस आउटपुट करण्यास लागणारा वेळ
- `merge_root`：सब्लॉक सारांश सरणीवर `@blake3.merge_root` द्वारे Merkle ट्री मर्जिंग करण्यास लागणारा वेळ
