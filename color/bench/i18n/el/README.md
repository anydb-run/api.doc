# color/bench

Σετ δοκιμών επιδόσεων για τη μετατροπή χρωματικών χώρων RGB/RGBA και YUV420, που μετρά την απόδοση κωδικοποίησης και αποκωδικοποίησης του [color](https://github.com/anydb-run/api/tree/main/color) και τη συγκρίνει με την εγγενή υλοποίηση αναφοράς σε C του `libwebp`.

## Τρόπος εκτέλεσης

Εκτέλεση των δοκιμαστικών προγραμμάτων MoonBit σε περιβάλλον Native ή Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Μεταγλώττιση και εκτέλεση του προγράμματος αναφοράς `libwebp` σε C, καθώς και εκτέλεση των δοκιμαστικών προγραμμάτων σύγκρισης MoonBit:

```bash
bun ./color/bench/script/run.js
```

Προεπισκόπηση ή δημιουργία διαγραμμάτων SVG σύγκρισης, καθώς και εκτέλεση ανάλυσης επιδόσεων:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Στοιχεία αξιολόγησης

- `rgb_to_yuv_512`: κωδικοποίηση RGB24 σε επίπεδο YUV420 με μέτρια ανάλυση (512×384)
- `rgba_to_yuv_1080p`: κωδικοποίηση RGBA32 σε επίπεδο YUV420 με πλήρη ανάλυση HD (1920×1080)
- `yuv_to_rgb_512`: ανάκτηση RGB24 από επίπεδο YUV420 με μέτρια ανάλυση (512×384)
- `yuv_to_rgba_1080p`: ανάκτηση RGBA32 από επίπεδο YUV420 με πλήρη ανάλυση HD (1920×1080)
