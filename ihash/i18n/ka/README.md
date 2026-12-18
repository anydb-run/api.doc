# ihash

AES-ის რაუნდის ფუნქციებზე და მრავალშრიან SIMD ხისებრ შეკეცვაზე დაფუძნებული მაღალსიჩქარიანი ჰეშირების, XOF-ისა და გადასვლადი საკვანძო ნაკადის ბიბლიოთეკა; ქცევით Rust-ის [ihash](https://github.com/u220/ihash) პროტოკოლთან არის თავსებადი და ყველა ბექენდის მიზნი უზრუნველყოფს იდენტურ ბიტურ ოუტპუტს.

Native მიზნები იყენებენ ARMv8 Crypto AES-ს და x86_64 AVX-512 VAES / AES-NI-ს (რუნტაიმზე განაწილებით; სკალარული უკუქცევა კომპატიბელურია აპარატურული ინსტრუქციების მქონე პროცესორების გარეშე მუშაობისთვის), Wasm მიზნებში ჩართულია SIMD128 VPERM AES, ხოლო Wasm-GC-სა და JS მიზნებში მუშაობს ნულოვანი ჰიპის გამოყოფის T-Table AES; იგი უზრუნველყოფს სხვადასხვა სიგანის დიჯესტებს, `Hasher`-ის ინკრემენტულ ჰეშირებასა და `seek` / `fork` მხარდაჭერით `Stream` საკვანძო ნაკადის მკითხველს.

## გამოყენების მაგალითი

`moon.pkg`-ში ჩართეთ:

```moonbit
import {
  "anydb/api/ihash",
}
```

გამოთვალეთ სხვადასხვა ბიტური სიგანის დიჯესტები, ინკრემენტულად ჩაწერეთ მონაცემები და წარმოქმენით დეტერმინისტული საკვანძო ნაკადი:

```moonbit
// ერთბაშად გამოთვალეთ 64-ბიტიანი და 256-ბიტიანი დიჯესტები
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// ინკრემენტულად ჩაწერეთ ნაკადში სხვადასხვა სკალარული მნიშვნელობა და ბაიტების სლაისები
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// შექმენით საკვანძო ნაკადი, რომელშიც შესაძლებელია მდებარეობაზე გადასვლა (seek) და განშტოება (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## ინტერფეისის აღწერა

### დიჯესტის გამოთვლა

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: იღებს ნულკოპირების `BytesView`-ს და, სურვილისამებრ, `seed`-ს, შემდეგ კი გამოთვლის სხვადასხვა სიგანის little-endian დიჯესტს
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: `FixedArray[Byte]`-ისთვის ნულკოპირების დიჯესტის ინტერფეისი

### ინკრემენტული ჩაწერა და ნაკადური საკვანძოები

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## წარმადობის შეფასება

${ ./bench.md }

შეფასების საწყისი კოდი და გრაფიკების შექმნის სკრიპტები ხელმისაწვდომია [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench) მისამართზე.
