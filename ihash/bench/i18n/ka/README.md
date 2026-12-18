# ihash/bench

არაკრიპტოგრაფიული მაღალსიჩქარიანი ჰეშისა და საკვანძო ნაკადის გენერირების საბაზისო შედარებითი პაკეტი, რომელიც [ihash](https://github.com/anydb-run/api/tree/main/ihash)-ს, MoonBit-ის სტანდარტული ბიბლიოთეკის `Hasher`-სა და Rust-ის საცნობარო განხორციელებას შორის გამტარუნარიანობას ადარებს.

## გაშვების წესი

გაუშვით release-ის საბაზისო ტესტი Native-ის ან Wasm-GC-ის გარემოში:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

გაუშვით Rust-ის საკონტროლო ჯგუფი და MoonBit-ის ჯვარედინი მიზნების ყოვლისმომცველი შეფასება:

```bash
bun ./ihash/bench/script/run.js
```

ნახეთ წინასწარ ან შექმენით შედარებითი SVG გრაფიკი, აგრეთვე გაუშვით წარმადობის ანალიზი:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## შეფასების პარამეტრები

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: სხვადასხვა შესატანი ბაიტის სიგრძის პირობებში `@ihash.hash64`-ისა და სტანდარტული ბიბლიოთეკის `Hasher`-ის დიჯესტის გამტარუნარიანობის შედარება
- `stream_1m`: `@ihash.Stream::fill`-ის მიერ უწყვეტად 1 MiB ფსევდოშემთხვევითი საკვანძო ნაკადის გენერირების გამტარუნარიანობა
