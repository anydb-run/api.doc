# icode/bench

ឈុតតេស្តប្រៀបធៀបប្រសិទ្ធភាពសេរីយ៉ាល់ MoonBit ដែលប្រៀបធៀបប្រសិទ្ធភាព និងទំហំរបស់ `icode`、`moonbitlang/protobuf` និងសៀវភៅស្តង់ដារ `@json` ក្រោមសំណុំទិន្នន័យដូចគ្នា។

## សំណុំទិន្នន័យសម្រាប់តេស្ត

- `log`៖ កំណត់ហេតុចូលប្រើប្រាស់បែបរចនាសម្ព័ន្ធ ១ម៉ឺន
- `mesh`៖ បណ្ដាញកំពូលត្រីកោណ 3D ចំនួន ២.៥ម៉ឺន
- `minecraft_savedata`៖ ឯកសាររក្សាទុកអ្នកលេងដែលបង្កប់ជាន់ស្រប ៥០០
- `mk48`៖ ស៊ុមអាប់ដេតអង្គធាតុ និងភូមិសាស្ត្រតាមពេលវេលាជាក់ស្តែង ១ពាន់

## ដំណើរការវាយតម្លៃ

ដំណើរការតេស្តប្រៀបធៀបកម្រិត release ដោយឡែកនៅលើ Native និង Wasm-GC៖

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

ដំណើរការការផ្ទៀងផ្ទាត់កូដ-ឌីកូដវិញទាំងអស់ និងតេស្ត smoke `@bench`៖

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## ការវិភាគប្រសិទ្ធភាព និងការបង្កើតគំនូរតាង

ប្រមូលសំណាកចំណុចក្តៅពី Native Time Profiler (macOS `xctrace`)៖

```bash
moon run --release --target native --profile icode/bench
```

នាំចេញកូដកណ្ដាលជាអក្សរ Wasm-GC (WAT) ដើម្បីវិភាគការបញ្ចូលផ្ទាល់ និងការត្រួតពិនិត្យព្រំដែន៖

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

មើលជាមុននៅក្នុងម៉ាស៊ីន ឬអាប់ឡូតគំនូរតាង SVG ប្រៀបធៀបសៀវភៅទាំងបី ហើយធ្វើបច្ចុប្បន្នភាពឯកសារវាយតម្លៃ៖

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
