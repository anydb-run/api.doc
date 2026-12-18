# icode/bench

Մուոնբիթ-ի սերիալացման հենանիշային թեստերի հավաքածուն՝ նույն տվյալների հավաքածուների վրա համեմատելով `icode`-ի, `moonbitlang/protobuf`-ի և ստանդարտ գրադարանի `@json`-ի կատարողականությունն ու ծավալը։

## Թեստային տվյալների հավաքածուներ

- `log`՝ 10 հազար կառուցակարգված մուտքի լոգեր
- `mesh`՝ 25 հազար եռանկյունի գագաթների 3D ցանց
- `minecraft_savedata`՝ 500 խորը ներդրված խաղացողի պահված խաղի տվյալներ
- `mk48`՝ 1 հազար իրական ժամանակի էնտիտիների և տեղանքի թարմացման կադրեր

## Գնահատման իրականացում

Թողարկման հենանիշային թեստերը գործարկել Native-ի և Wasm-GC-ի շրջանակներում առանձին՝

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Գործարկել կոդավորման-վերծանման բոլոր հակադարձ ստուգումներն ու `@bench`-ի ծխային թեստերը՝

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Կատարողականության վերլուծություն և գծապատկերների ստեղծում

Հավաքել Native Time Profiler-ի ամենաշատը ժամանակ ծախսող նմուշները (macOS-ի `xctrace`-ով)՝

```bash
moon run --release --target native --profile icode/bench
```

Արտահանել Wasm-GC-ի տեքստային միջանկյալ կոդը (WAT)՝ ներդրումներն ու սահմանային ստուգումները վերլուծելու համար՝

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Տեղային կերպով դիտարկել կամ վերբեռնել երեք գրադարանների համեմատական SVG գծապատկերը և թարմացնել գնահատման փաստաթուղթը՝

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
