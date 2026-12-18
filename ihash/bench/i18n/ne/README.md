# ihash/bench

गैर-क्रिप्टोग्राफिक उच्च-गति ह्यास र कुञ्जी प्रवाह उत्पादनको बेन्चमार्क सुट, [ihash](https://github.com/anydb-run/api/tree/main/ihash) लाई MoonBit मानक लाइब्रेरीको `Hasher` र Rust को सन्दर्भ कार्यान्वयनसँग थ्रुपुट तुलना गर्छ।

## सञ्चालन विधि

Native वा Wasm-GC मा release बेन्चमार्क सञ्चालन गर्नुहोस्:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Rust नियन्त्रण समूह र MoonBit को क्रस-टार्गेट समग्र मूल्याङ्कन सञ्चालन गर्नुहोस्:

```bash
bun ./ihash/bench/script/run.js
```

तुलनात्मक SVG चार्टको पूर्वावलोकन वा उत्पादन गर्नुहोस्, र प्रदर्शन विश्लेषण सञ्चालन गर्नुहोस्:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## मूल्याङ्कन आइटम

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: विभिन्न इनपुट बाइट लम्बाइमा `@ihash.hash64` र मानक लाइब्रेरी `Hasher` को सारांश थ्रुपुटको तुलना
- `stream_1m`: `@ihash.Stream::fill` द्वारा लगातार 1 MiB कृत्रिम-यादृच्छिक कुञ्जी प्रवाह उत्पादनको थ्रुपुट
