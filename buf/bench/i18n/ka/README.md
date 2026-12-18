# buf/bench

მაღალი წარმადობის ბაიტების ბუფერებისა და ნულოვანი კოპირების სკანირების ბენჩმარკის ნაკრები, რომელიც შეადარებს [buf](https://github.com/anydb-run/api/tree/main/buf)-ს (`ByteBuf` და `ReadBuf`) სტანდარტული ბიბლიოთეკის `@buffer.Buffer`-ს, `BytesView`-სა და სკალარული მნიშვნელობების პარსინგის რეალიზაციებს.

## გაშვების მეთოდი

გაუშვით release ბენჩმარკები Native ან Wasm-GC გარემოში:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

გაუშვით ბენჩმარკის სკრიპტით და გამოსცემთ შედარებით გრაფიკებს ან პროფილირების ცხელი წერტილებს:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## შეფასების პუნქტები

- `push_u32_le_4k` / `push_u64_le_4k`: ლიტლ-ენდიანი 32- და 64-ბიტიანი უნიშნლო მთელი რიცხვების პარტიული ჩაწერა
- `push_bytes_64k` / `push_utf8_4k`: დიდი ბაიტების ნაჭრების დამატება და ASCII/UTF-8 სტრიქონების კოდირებით ჩაწერა
- `frame_mux_4k`: სიგრძის შემდგომი შევსებით (`patch_uint32_le`) მრავალჩარჩოიანი ბინარული პაკეტების მულტიპლექსური ჩაწერა
- `find_byte_4k` / `find_crlf_4k`: `ReadBuf`-ის ერთი ბაიტის (`\n`) და სტრიქონის გადასვლის (`\r\n`) მაღალსიჩქარიანი სკანირება
- `parse_i64_64x18`: `ReadBuf::parse_ascii_int64`-ის საშუალებით ASCII ათობითი მთელი რიცხვების პარტიული პარსინგი
