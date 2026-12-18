# ihash/bench

ឈុតវាស់វែងសម្រាប់ហាសល្បឿនលឿនមិនមែនជាក្រិបតូក្រាហ្វិក និងការបង្កើតលំហូរគន្លឹះ ដោយប្រៀបធៀបបរិមាណដំណើរការរបស់ [ihash](https://github.com/anydb-run/api/tree/main/ihash) ជាមួយ `Hasher` ក្នុងសៀវភៅស្តង់ដាររបស់ MoonBit និងការអនុវត្តយោងរបស់ Rust។

## វិធីដំណើរការ

ដំណើរការវាស់វែងកំណែ release ក្រោម Native ឬ Wasm-GC៖

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

ដំណើរការក្រុមប្រៀបធៀប Rust និងការវាយតម្លៃសរុបឆ្លងគោលដៅរបស់ MoonBit៖

```bash
bun ./ihash/bench/script/run.js
```

មើលជាមុន ឬបង្កើតគំនូរតាង SVG ប្រៀបធៀប ព្រមទាំងដំណើរការវិភាគប្រតិបត្តិកម្ម៖

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## ប្រធានបទវាស់វែង

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`៖ ការប្រៀបធៀបបរិមាណដំណើរការរបស់សារសង្ខេបរវាង `@ihash.hash64` និង `Hasher` ក្នុងសៀវភៅស្តង់ដារ នៅពេលប្រើប្រាស់ទិន្នន័យបៃត៍ដែលមានប្រវែងខុសៗគ្នា
- `stream_1m`៖ បរិមាណដំណើរការរបស់ `@ihash.Stream::fill` ក្នុងការបង្កើតលំហូរគន្លឹះក្លែងចៃដន្យចំនួន 1 MiB ជាបន្តបន្ទាប់
