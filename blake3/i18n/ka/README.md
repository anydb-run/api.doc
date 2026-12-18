# blake3

BLAKE3 კრიპტოგრაფიული ჰაშისა და ჩანკური Merkle-ის ქვედარბაზის ვალიდაციის ბიბლიოთეკა; ინტერფეისი და ქცევა Rust [b3_tree](https://github.com/u220/b3_tree) სპეციფიკაციასთან თავსებადია.

მხარს უჭერს ერთჯერად ჰაშირებას, სტრიმულ ინკრემენტულ რეზიუმეს, XOF-ის ნებისმიერი სიგრძის გაფართოებულ გამოსასრულს, კვანძით ხაზოვან ავთენტიფიკაციას, კონტექსტური კვანძის დერვაციას, თითო ჩანკის ქვეჰაშის მოუცემლობასა და სტრიმულ ჩანკურ შეერთებას (`Merger`); Native სამიშვნელოებზე აქტიურებს ARMv8 NEON და x86_64 AVX-512F+BW / AVX2 რუნტაიმ დისპეჩის C გაფართოებებს, Wasm სამიშვნელოებზე აქტიურებს SIMD128 პარალელურ კომპრესიას, Wasm-GC და JS სამიშვნელოებზე აღმრავლებს ნულოვანი გამოყოფითი სკალარული რეგისტრის რეალიზაციას.

## გამოყენების მაგალითები

`moon.pkg`-ში შემოიტანეთ:

```moonbit
import {
  "anydb/api/blake3",
}
```

სტანდარტული რეზიუმის, კვანძით ჰაშისა და ჩანკული ინკრემენტული შეერთების გამოთვლა:

```moonbit
// სტანდარტული ერთჯერადი ჰეშირება და სლაისის ჰეშირება
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// გასაღებით ავტენტიფიკაცია და კონტექსტური გასაღების წარმოქმნა
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// ერთჯერადი გამოტანა თითო ჩანკის ქვეჰაშის, გადაწყვეტის შემდეგ გაგრძელებისა და ჩანკული ვალიდაციისთვის
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// დამოუკიდებლად გამოთვლის ერთი მონაცემთა ჩანკის ქვეჰაშს offset-ზე, შემდეგ ჩართიერი შეერთებით აღადგენს ფესვის ჰაშს
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

სტრიმული ინკრემენტული ჰაშირება, თითო ჩანკის ქვეჰაშის მოუცემლობა და სტრიმული ფესვის შეერთება:

```moonbit
// სტანდარტული ნაკადური ჩაწერა და გაფართოებული გამონაწევი (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// სტრიმული ჩაწერა და ჩანკის საზღვრებზე ქვეჰაშის მოუცემლობის გააქტიურება
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// სტრიმული შეერთებლის გამოყენებით ჩართიერი ჩასვით ქვეჰაშებიდან ფესვის ჰაშის აღდგენა
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## ინტერფეისის აღწერა

### ძირითადი დიჯესტები და გასაღებიანი რეჟიმები

- `empty_hash()`: ცარიელი შესასვლელისთვის სტანდარტული BLAKE3 რეზიუმის დაბრუნება
- `hash(data)`: `BytesView`-ის სტანდარტული რეზიუმის გამოთვლა
- `hash_xof(data, out_len)`: წარმოქმნის მითითებული ბაიტების სიგრძის გაფართოებულ გამონაწევ დიჯესტს
- `keyed_hash(key, data)`: კვანძის გამოყენებით BLAKE3-MAC-ის გამოთვლა
- `derive_key(context, key_material)`: დომენის განცვალვების კონტექსტური სტრინგის საფუძველზე კვანძის დერვაცია
- `hash_uint64_block(m0, ..., m15, block_len)`: მესიჯის რეგისტრებში ჩატვირთულ ერთ ჩანკზე ნულოვანი გამოყოფითი კომპრესიის შესრულება და little-endian რიგით პირველი 64-ბიტური მთელირიცხვიანის დაბრუნება

### ჩანკური ქვედარბაზი და პარალელური შეერთება

- `hash_with(data, on_block, block_size?)`: 2-ის ხარისხის ჩანკური სიგრძით გასვლა, თითო ჩანკის `(offset, block_len, sub_hash)` გამოტანა და ფესვის ჰაშის დაბრუნება
- `hash_blocks(data, block_size?)`: `(root_hash, block_hashes)` ტუპლის დაბრუნება
- `part_hash(offset, is_only, data, block_size?)`: `offset`-ზე გასწორებულ პოზიციაზე ერთი ჩანკის მონაცემთა ქვეჰაშის დამოუკიდებელი გამოთვლა (თუ მთლიანი სიგრძე ერთ ჩანკზე მეტი არ არის, `is_only = true` მითითებული იქნება)
- `merge_root(hashes)`: ერთჯერადი ჩართიერი თითო ჩანკის ქვეჰაშების შეერთებით ფესვის რეზიუმის აღდგენა
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()` — სტრიმული ინკრემენტული ქვეჰაშების შეერთება

### ნაკადური ინკრემენტული გამოთვლები და მუდმივები

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: სხვადასხვა სტრიმული ჰაშერის აწყობა
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: `BytesView` მონაცემთა ინკრემენტული დამატება, რეზიუმის ამოღება ან მდგომარეობის გადაყვანა
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: სტანდარტული სიგრძის მუდმივები
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`, `message()` მეთოდის მიწოდება

## წარმადობის შეფასება

${ ./bench.md }

ბენჩმარკის წყარო და გრაფიკული სკრიპტი იხილეთ [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench) მისა.
