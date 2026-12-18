# blake3/bench

BLAKE3-ის კრიპტოგრაფიული ჰეშებისა და ბლოკური ქვე-ხის შეერთების წარმადობის საბაზისო ნაკრები, რომელიც ზომავს ჯვარედინი მიზნების ტრანსპორტირების ტევადობას და ადარებს ოფიციალურ Rust `blake3`-სა და `b3_tree`-ს.

ძირითადი ბიბლიოთეკა მდებარეობს [blake3](https://github.com/anydb-run/api/tree/main/blake3), საყოველთაო საბაზისო ინსტრუმენტები იხილეთ [bench](https://github.com/anydb-run/api/tree/main/bench).

## გაშვების წესი

გაუშვით release საბაზისო ტესტი Native ან Wasm-GC რეჟიმში (გამოაქვს JSON მაჩვენებლები):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

გაუშვით Rust საკონტროლო ჯგუფი და MoonBit-ის ჯვარედინი მიზნის სწრაფი შეფასება:

```bash
bun ./blake3/bench/script/run.js
```

ლოკალურად წინასწარ ნახეთ ან შექმენით შედარებითი SVG დიაგრამა, ასევე გაუშვით ცხელი წერტილების სემპლინგი და WAT-ანალიზი:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## შეფასების პროექტები

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: სხვადასხვა შესატანი მოცულობისას `@blake3.hash`-ის ერთჯერადი დავალების ტევადობა
- `hash_blocks_4m`: დიდი ბლოკის ტვირთზე `@blake3.hash_blocks`-ის მიერ ყველა ქვებლოკის ჰეშის გამოსატანად საჭირო დრო
- `merge_root`: `@blake3.merge_root`-ის მიერ ქვებლოკების დავალების მასალაზე Merkle-ის ხის შეერთების შესასრულებლად საჭირო დრო
