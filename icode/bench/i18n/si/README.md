# icode/bench

මූන්බිට් ශ්‍රේණිගත කිරීමේ පදනම් පරීක්ෂණ කට්ටලය, එකම දත්ත කට්ටල සමූහයක් යටතේ `icode`, `moonbitlang/protobuf` සහ ප්‍රමිත ලයිබ්‍රරිය `@json` යන ඒවායේ කාර්යසාධනය සහ ප්‍රමාණය සංසන්දනය කරයි.

## පරීක්ෂණ දත්ත කට්ටල

- `log`: ව්‍යුහගත ප්‍රවේශ ලොග් 10,000ක්
- `mesh`: 3D ත්‍රිකෝණ ශීර්ෂ ජාල 25,000ක්
- `minecraft_savedata`: ගැඹුරින් සම්බන්ධිත ක්‍රීඩක ගබඩා 500ක්
- `mk48`: සජීවී ඒකක සහ භූමි යාවත්කාලීන ෆ්‍රේම් 1,000ක්

## ඇගයීම ධාවනය කිරීම

Native සහ Wasm-GC යන දෙකෙහිම release පදනම් පරීක්ෂණ ධාවනය කරන්න:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

සියලුම කේතනය-විකේතනය ආපසු-පරීක්ෂණ සහ `@bench` ස්මෝක් පරීක්ෂණ ධාවනය කරන්න:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## කාර්යසාධන විශ්ලේෂණය සහ ප්‍රස්තාර නිර්මාණය

Native Time Profiler උණුසුම් නියැදි රැස් කරන්න (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Wasm-GC පෙළ මධ්‍යම කේතය (WAT) අපනයනය කර, අන්තර්ගත කිරීම් සහ සීමා පරීක්ෂණ විශ්ලේෂණය කරන්න:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

ලයිබ්‍රරි තුන සංසන්දනය කරන SVG ප්‍රස්තාරය දේශීයව පූර්වාභිලිමය කරන්න හෝ ඉවහල් කර, ඇගයීම් ලේඛනය යාවත්කාලීන කරන්න:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
