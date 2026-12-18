# icode/bench

ഒരേ ഡാറ്റാസെറ്റ് കൂട്ടത്തിൽ `icode`, `moonbitlang/protobuf`, സ്റ്റാൻഡേർഡ് ലൈബ്രറിയായ `@json` എന്നിവയുടെ പ്രകടനവും വലുപ്പവും താരതമ്യം ചെയ്യുന്ന MoonBit സീരിയലൈസേഷൻ ബെഞ്ച്മാർക്കിംഗ് ടെസ്റ്റ് സ്യൂട്ട്.

## ടെസ്റ്റ് ഡാറ്റാസെറ്റുകൾ

- `log`: 10,000 ഘടനാപരമായ ആക്സസ് ലോഗുകൾ
- `mesh`: 25,000 3D ത്രികോണ ശിഖ്റ ഗ്രിഡുകൾ
- `minecraft_savedata`: 500 ആഴത്തിൽ നെസ്റ്റ് ചെയ്ത കളിക്കാരൻ സേവ് ഡാറ്റകൾ
- `mk48`: 1,000 റിയൽ-ടൈം എന്റിറ്റി-ഭൂപ്രദേശ അപ്ഡേറ്റ് ഫ്രെയിമുകൾ

## മൂല്യനിർണയം നടത്തുക

Native-ലും Wasm-GC-ലും വെവ്വേറെ release ബെഞ്ച്മാർക്കുകൾ റൺ ചെയ്യുക:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

എല്ലാ എൻകോഡ്-ഡീകോഡ് റൗണ്ട്-ട്രിപ്പ് പരിശോധനകളും `@bench` സ്മോക് ടെസ്റ്റുകളും റൺ ചെയ്യുക:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## പ്രകടന വിശകലനവും ചാർട്ട് സൃഷ്ടിയും

Native Time Profiler-ന്റെ ഹോട്ട്‌സ്പോട്ട് സാമ്പിളുകൾ ശേഖരിക്കുക (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Wasm-GC ടെക്സ്റ്റ് ഇന്റർമീഡിയറ്റ് കോഡ് (WAT) എക്സ്പോർട്ട് ചെയ്ത് ഇൻലൈനിങ്ങും ബൗണ്ടറി ചെക്കുകളും വിശകലനം ചെയ്യുക:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

മൂന്ന് ലൈബ്രറി താരതമ്യ SVG ചാർട്ടുകൾ പ്രാദേശികമായി പ്രിവ്യൂ ചെയ്യുകയോ അപ്ലോഡ് ചെയ്യുകയോ ചെയ്ത് മൂല്യനിർണയ ഡോക്യുമെന്റ് അപ്ഡേറ്റ് ചെയ്യുക:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
