# color/bench

RGB/RGBA અને YUV420 કલર સ્પેસ રૂપાંતરણ માટેનું પ્રદર્શન બેન્ચમાર્ક સુિતટ, જે [color](https://github.com/anydb-run/api/tree/main/color) ના એન્કોડિંગ અને ડિકોડિંગ થ્રુપુટ માપે છે, અને `libwebp` C નેટિવ રેફરન્સ અમલીકરણ સાથે તુલના કરે છે.

## ચલાવવાની રીત

Native અથવા Wasm-GC હેઠળ MoonBit બેન્ચમાર્ક ચલાવો:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

`libwebp` C રેફરન્સ પ્રોગ્રામ કંપાઇલ કરી ચલાવો અને MoonBit તુલનાત્મક બેન્ચમાર્ક અમલમાં મૂકો:

```bash
bun ./color/bench/script/run.js
```

તુલનાત્મક SVG ચાર્ટનું પૂર્વાવલોકન કરો અથવા બનાવો, અને પ્રદર્શન પ્રોફાઇલિંગ ચલાવો:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## મૂલ્યાંકન પ્રોજેક્ટ્સ

- `rgb_to_yuv_512`: મધ્યમ રિઝોલ્યુશન (512×384) RGB24 થી YUV420 પ્લેનર એન્કોડિંગ
- `rgba_to_yuv_1080p`: ફુલ HD (1920×1080) RGBA32 થી YUV420 પ્લેનર એન્કોડિંગ
- `yuv_to_rgb_512`: મધ્યમ રિઝોલ્યુશન (512×384) YUV420 થી RGB24 પુનઃસ્થાપિત
- `yuv_to_rgba_1080p`: ફુલ HD (1920×1080) YUV420 થી RGBA32 પુનઃસ્થાપિત
