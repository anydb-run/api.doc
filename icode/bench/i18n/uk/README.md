# icode/bench

Набір еталонних тестів серіалізації MoonBit, що порівнює продуктивність та розмір `icode`, `moonbitlang/protobuf` і стандартної бібліотеки `@json` на спільному наборі даних。

## Набір тестових даних

- `log`：10 тис. структурованих журналів доступу
- `mesh`：сітка з 25 тис. вершин 3D-трикутників
- `minecraft_savedata`：500 глибоко вкладених збережень гравців
- `mk48`：1 тис. кадрів оновлень сутностей і рельєфу в реальному часі

## Запуск оцінювання

Запустити еталонні тести у режимі release як під Native, так і під Wasm-GC：

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Виконати всі перевірки зворотного циклу кодування/декодування та дим-тести `@bench`：

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Профілювання продуктивності та генерація діаграм

Зібрати вибірки гарячих точок за допомогою Native Time Profiler (`xctrace` на macOS)：

```bash
moon run --release --target native --profile icode/bench
```

Експортувати текстовий проміжний код Wasm-GC (WAT) для аналізу інлайнування та перевірки меж：

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Оглянути локально або завантажити SVG-діаграму порівняння трьох бібліотек і оновити документацію з оцінювання：

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
