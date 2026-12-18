# anydb/icode

Native (LLVM)-სა და Wasm-GC-ის ორმაგი მიზნისთვის განკუთვნილი MoonBit-ის სვეტოვანი ბინარული სერიალიზაციისა და დესერიალიზაციის ბიბლიოთეკა, რომელიც Rust-ის ვერსია `icode`-სა და JS-ის ვერსია `@i18n.site/icode`-თან little-endian სასიგნო პროტოკოლის შესაბამისად ბაიტ-ბაიტად ურთიერთგამომყვანი მუშაობს.

ერთი ტიპის ველები სვეტებად გადაწყობილია; ბიტული კომპრესიის, PFOR-ის გამონაკლისების აღდგენის, მწკდარი სტრიქონული ლექსიკონისა და v128 SIMD / სკალარული არხების კომბინაცია უზრუნველყოფს როგორც მაღალ გამტარუნარიანობას, ისე კოდირების მცირე ზომას.

## ინსტალაცია და კონფიგურაცია

პროექტში დაამატეთ რუნტაიმის დამოკიდებულებები და დააინსტალირეთ კოდის გენერირების საკომანდო ხაზის ინსტრუმენტი:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

იმ პაკეტის კატალოგში, სადაც საჭიროა კოდირება-დეკოდირება, დააყენეთ `moon.pkg` (გამოიყენეთ MoonBit-ის გარე ინსტრუმენტების ატრიბუტების სახელწოდებათა სივრცე `#icode.*`; კომპილატორი ნულ გაფრთხილებას გამოიტანს და არცერთი გაფრთხილების გამორთვის საჭიროება არ არის):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## სწრაფი დაწყება

სტრუქტურას ან ენუმს დაუმატეთ ანოტაცია `#icode._` (ან ცალკე დაამატეთ `#icode.encode` / `#icode.decode`):

```moonbit
#icode._
pub enum Kind {
  Sensor
  Gateway
}

#icode._
pub struct Metric {
  id : UInt
  kind : Kind
  label : String
  value : Float
}
```

გაუშვით `icode-gen` იმავე კატალოგში `*.icode.mbt` კოდირებისა და დეკოდირების კოდის შესაქმნელად (CI-ის შემოწმების რეჟიმში გამოიყენეთ `icode-gen --check`):

```bash
icode-gen
icode-gen --check
```

ბიზნეს-კოდში პირდაპირ სერიალიზაცია ან დესერიალიზაცია:

```moonbit
// პირდაპირი კოდირება და დეკოდირება
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// გამომავალი ბუფერის ხელახლა გამოყენება მეხსიერების ალოკაციის შესამცირებლად
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// დეკოდირების სიგრძის მორგებული ზედა ზღვარი (მავნე დაზიანებული შეყვანის მიმართება)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## მოდულების შემადგენლობა

- `anydb/icode/lib`: ძირითადი სვეტოვანი ბინარული რუნტაიმი (`Encode`, `Decode`, `Out`, `IcodeError`, SIMD-ისა და სკალარული კომპრესიის დეკოდერები)
- `anydb/icode/ast`: `moonbitlang/parser`-ზე დაფუძნებული `#icode.*` სინტაქსის გასაშლელი და კოდის გენერატორი ბიბლიოთეკა
- `anydb/icode/icode-gen`: დამოუკიდებელი შესრულებადი კოდის გენერატორი `icode-gen`, რომელიც ავლენს წყარო კოდს და ქმნის `*.icode.mbt`

## წარმადობის შეფასება

`log`, `mesh`, `minecraft_savedata` და `mk48` ოთხი საბაზისო ნაკრების საფუძველზე, Native (Apple M2 Max) და Wasm-GC (moonrun release) გარემოებში ოფიციალურ `moonbitlang/protobuf`-სა და `@json`-თან შედარება:

- `moonbitlang/protobuf`-თან შედარებით: ორი მიზნისთვის სერიალიზაციის გეომეტრიული საშუალო გამტარუნარიანობა 16.5-ჯერ გაიზარდა (Native 31.0x, Wasm-GC 8.8x), დესერიალიზაციისას კი 10.8-ჯერ (Native 8.9x, Wasm-GC 13.0x); საწყისი მოცულობა 57.5%-ით შემცირდა
- `core/json`-თან შედარებით: ორი მიზნისთვის სერიალიზაციის გეომეტრიული საშუალო გამტარუნარიანობა 23.6-ჯერ გაიზარდა (Native 33.1x, Wasm-GC 16.8x), დესერიალიზაციისას კი 28.8-ჯერ (Native 26.7x, Wasm-GC 31.1x); საწყისი მოცულობა 87.6%-ით შემცირდა

![MoonBit-ის სერიალიზაციისა და დესერიალიზაციის გამტარუნარიანობის შედარება (Native და Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit-ის კოდირების ზომის შედარება (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
