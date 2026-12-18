# icode/bench

MoonBit serializatsiya bazaviy testlar to'plami — bir xil ma'lumotlar to'plamida `icode`, `moonbitlang/protobuf` va standart kutubxonadagi `@json` unumdorligi hamda hajmini taqqoslaydi.

## Test ma'lumotlari to'plami

- `log`: 10 mingta tuzilgan kirish loglari
- `mesh`: 25 mingta 3D uchburchak uchlari tarmog'i
- `minecraft_savedata`: 500 ta chuqur ichma-ich joylashgan o'yinchi saqlanma fayli
- `mk48`: 1 mingta real vaqt rejimida yangilangan obyektlar va yer sirti kadrari

## Baholashni ishga tushirish

Native va Wasm-GC muhitlarida release bazaviy testlarini alohida ishga tushiring:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Barcha kodlash-dekodlash ikki tomonlama tekshiruvlari hamda `@bench` dastlabki testlarini ishga tushiring:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Unumdorlik tahlili va grafiklarni yaratish

Native Time Profiler yordamida eng ko'p vaqt sarflaydigan namunalarni yig'ing (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Wasm-GC matnli oraliq kodini (WAT) eksport qilib, ichki funksiyalarni qo'shish va chegaraviy tekshiruvlarni tahlil qiling:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Uchta kutubxona taqqoslangan SVG grafiklarini mahalliy ko'rib chiqing yoki yuklab, baholash hujjatlarini yangilang:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
