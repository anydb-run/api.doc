# color/bench

RGB/RGBA, YUV420 എന്നീ കളർ സ്പേസുകൾ തമ്മിലുള്ള പരിവർത്തന പ്രകടന ബെഞ്ച്മാർക്ക് സ്യൂട്ട്; [color](https://github.com/anydb-run/api/tree/main/color)-ന്റെ എൻകോഡിങ്, ഡീകോഡിങ് ത്രൂപ്പുട്ട് അളക്കുകയും `libwebp`-ന്റെ C നേറ്റീവ് റഫറൻസ് ഇംപ്ലിമെന്റേഷനുമായി താരതമ്യം ചെയ്യുകയും ചെയ്യുന്നു.

## പ്രവർത്തിപ്പിക്കുന്ന രീതി

Native അല്ലെങ്കിൽ Wasm-GC പരിസ്ഥിതിയിൽ MoonBit ബെഞ്ച്മാർക്ക് പ്രവർത്തിപ്പിക്കുക:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

`libwebp` C റഫറൻസ് പ്രോഗ്രാം കമ്പൈൽ ചെയ്ത് പ്രവർത്തിപ്പിക്കുകയും MoonBit താരതമ്യ ബെഞ്ച്മാർക്ക് നിർവഹിക്കുകയും ചെയ്യുക:

```bash
bun ./color/bench/script/run.js
```

താരതമ്യ SVG ചാർട്ടുകൾ പ്രിവ്യൂ ചെയ്യുകയോ സൃഷ്ടിക്കുകയോ ചെയ്യുക; പ്രകടന പ്രൊഫൈലിങ്ങും പ്രവർത്തിപ്പിക്കുക:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## മൂല്യനിർണയ ഘടകങ്ങൾ

- `rgb_to_yuv_512`: മധ്യമ റെസല്യൂഷനിലുള്ള (512×384) RGB24-നെ YUV420 പ്ലെയിൻ എൻകോഡിംഗ്
- `rgba_to_yuv_1080p`: ഫുൾ HD (1920×1080) RGBA32-നെ YUV420 പ്ലെയിൻ എൻകോഡിംഗ്
- `yuv_to_rgb_512`: മധ്യമ റെസല്യൂഷനിലുള്ള (512×384) YUV420-നെ RGB24 ആയി റീസ്റ്റോർ ചെയ്യൽ
- `yuv_to_rgba_1080p`: ഫുൾ HD (1920×1080) YUV420-നെ RGBA32 ആയി റീസ്റ്റോർ ചെയ്യൽ
