# blake3/bench

BLAKE3 криптографиялык хэши жана блоктук субагачтарды бириктирүүнүн өндүрүмдүүлүгүн өлчөөчү бенчмарк топтом; максаттуу платформалар аралык өткөрүмдүүлүктү өлчөп, расмий Rust `blake3` жана `b3_tree` китепканалары менен салыштырмалуу баалоо жүргүзөт.

Негизги китепкана [blake3](https://github.com/anydb-run/api/tree/main/blake3) каталогунда, жалпы бенчмарк куралдары [bench](https://github.com/anydb-run/api/tree/main/bench) каталогунда жайгашкан.

## Иштетүү ыкмасы

Native же Wasm-GC режиминде release бенчмарктын иштетилет (JSON көрсөткүчтөр чыгарылат):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Rust салыштырмалуу тобун жана MoonBit платформалар аралык комплекстүү баалоо иштетилет:

```bash
bun ./blake3/bench/script/run.js
```

Жергиликтүү алдын ала көрүнүштү же салыштыруучу SVG диаграммасын түзүү, ошондой эле активдүү бөлүктөрдүн профилин жана WAT талдоосун иштетүү:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Баалоо көрсөткүчтөрү

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: ар кандай киргизүү көлөмдөрүндө `@blake3.hash` функциясынын бир жолку хэш чыгаруу өткөрүмдүүлүгү
- `hash_blocks_4m`: `@blake3.hash_blocks` функциясынын чоң көлөмдүү жүктөмдөн бардык субблок хэштерин чыгарууга кеткен убакыт
- `merge_root`: `@blake3.merge_root` функциясынын субблок хэштеринин массивин Merkle агачы боюнча бириктирүүгө кеткен убакыт
