# ihash/bench

गैर-क्रिप्टोग्राफिक हाई-स्पीड हैशिंग और की-स्ट्रीम जनरेशन के लिए बेंचमार्क सूट, जो [ihash](https://github.com/anydb-run/api/tree/main/ihash) की थ्रूपुट की तुलना MoonBit स्टैंडर्ड लाइब्रेरी के `Hasher` और Rust रेफरेंस इम्प्लीमेंटेशन से करता है।

## चलाने का तरीका

Native या Wasm-GC के तहत रिलीज़ बेंचमार्क चलाएँ:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Rust कंट्रोल ग्रुप और MoonBit क्रॉस-टारगेट कॉम्प्रिहेंसिव इवैल्यूएशन चलाएँ:

```bash
bun ./ihash/bench/script/run.js
```

तुलनात्मक SVG चार्ट का पूर्वावलोकन करें या जेनरेट करें, साथ ही परफॉर्मेंस प्रोफाइलिंग भी चलाएँ:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## मूल्यांकन आइटम

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: विभिन्न इनपुट बाइट लंबाई पर `@ihash.hash64` और स्टैंडर्ड लाइब्रेरी `Hasher` के डाइजेस्ट थ्रूपुट की तुलना
- `stream_1m`: `@ihash.Stream::fill` द्वारा लगातार 1 MiB स्यूडो-रैंडम की-स्ट्रीम जेनरेट करने की थ्रूपुट
