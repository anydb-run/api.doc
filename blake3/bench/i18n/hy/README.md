# blake3/bench

BLAKE3 կրիպտոգրաֆիկ հեշերի և բլոկային ենթատների միաձուլման արդյունավետության չափման հավաքածու, որը չափում է խաչաձև թիրախային անցողունակությունը և համեմատում է պաշտոնական Rust-ի `blake3`-ի ու `b3_tree`-ի հետ։

Հիմնական գրադարանը գտնվում է [blake3](https://github.com/anydb-run/api/tree/main/blake3) հասցեում, իսկ ընդհանուր չափման գործիքները՝ [bench](https://github.com/anydb-run/api/tree/main/bench) հասցեում։

## Գործարկման եղանակը

Գործարկեք release չափումները Native-ի կամ Wasm-GC-ի մեջ (արտադրվում են JSON ցուցանիշներ)՝

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Գործարկեք Rust-ի համեմատական խումբն ու MoonBit-ի խաչաձև թիրախային համակցված չափումները՝

```bash
bun ./blake3/bench/script/run.js
```

Տեղային նախադիտում կամ համեմատական SVG գծապատկերների ստեղծում, ինչպես նաև ակտիվ հատվածների նմուշառումն ու WAT վերլուծություն՝

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Չափման ցուցանիշները

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`՝ տարբեր մուտքային ծավալների դեպքում `@blake3.hash`-ի մեկ անգամյա ամփոփագրի անցողունակություն
- `hash_blocks_4m`՝ `@blake3.hash_blocks`-ի կողմից մեծ բեռի վրա բոլոր ենթաբլոկների հեշերն արտադրելու համար պահանջվող ժամանակը
- `merge_root`՝ `@blake3.merge_root`-ի կողմից ենթաբլոկների ամփոփագրերի շարքի վրա Merkle ծառի միաձուլում կատարելու համար պահանջվող ժամանակը
