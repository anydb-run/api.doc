# icode/bench

Set brofion cyfeirnodol ar gyfer cyfresioli MoonBit, sy'n cymharu perfformiad a maint `icode`, `moonbitlang/protobuf` a'r llyfrgell safonol `@json` ar yr un setiau data.

## Setiau data profi

- `log`: 10 mil o gofnodion mynediad strwythuredig
- `mesh`: 25 mil o gridiau fertigau triongl 3D
- `minecraft_savedata`: 500 o ffeiliau cadw chwaraewyr wedi'u neilltuo'n dwyn
- `mk48`: 1 mil o fframiau diweddaru eneidiau a thirwedd mewn amser real

## Gweithredu'r asesiad

Gweithredu'r profion cyfeirnodol rhyddhau dan Native a Wasm-GC ar wahân:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Gweithredu holl wiriadau codi a dadgodi mynd a dod, ynghyd â phrofion mwg `@bench`:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Dadansoddi perfformiad a chynhyrchu siartiau

Casglu samplau pwynt poeth gan y Native Time Profiler (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Allforio'r canol-god testunol Wasm-GC (WAT) i ddadansoddi ymgyfuno a gwiriadau ffin:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Rhagolwg lleol neu uwchlwytho siart SVG sy'n cymharu'r tair llyfrgell, ac adnewyddu'r ddogfen asesiad:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
