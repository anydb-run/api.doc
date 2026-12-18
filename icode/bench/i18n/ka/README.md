# icode/bench

MoonBit სერიალიზაციის ბენჩმარკის ნაკრები, რომელიც ერთი და იმავე მონაცემთა ნაკრებზე ადარებს `icode`-ის, `moonbitlang/protobuf`-ისა და სტანდარტული ბიბლიოთეკის `@json` წარმადობასა და ზომას.

## სატესტო მონაცემთა ნაკრები

- `log`: 10 000 სტრუქტურირებული წვდომის ლოგი
- `mesh`: 25 000 3D სამკუთხედის წვეროების მრეცხმესი
- `minecraft_savedata`: 500 ღრმად ჩაშენებული მოთამაშის შენახული მდგომარეობა
- `mk48`: 1 000 რეალურ დროში ენტიტეტებისა და რელიეფის განახლების კადრი

## შეფასების ჩატარება

გამოუშვით release ბენჩმარკი Native-სა და Wasm-GC-ში:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

გამოუშვით კოდირებისა და დეკოდირების ყველა უკუკავშირის შემოწმება და `@bench` სმოკ-ტესტი:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## წარმადობის ანალიზი და გრაფიკების გენერირება

შეგროვეთ Native Time Profiler-ის hotspot-ის ნიმუშები (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

ექსპორტირეთ Wasm-GC-ის ტექსტური შუამავალი კოდი (WAT) ინლაინინგისა და საზღვრების შემოწმების ანალიზისთვის:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

ლოკალურად გადახედეთ ან ატვირთეთ სამი ბიბლიოთეკის შედარებითი SVG გრაფიკი და განაახლეთ შეფასების დოკუმენტაცია:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
