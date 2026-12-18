# icode/bench

Набор эталонных тестов сериализации MoonBit: сравнение производительности и размера кода `icode`, `moonbitlang/protobuf` и стандартной библиотеки `@json` на одном наборе данных.

## Набор данных для тестирования

- `log`: 10 000 структурированных записей журнала доступа
- `mesh`: 25 000 трёхмерных треугольных вершинных сеток
- `minecraft_savedata`: 500 глубоко вложенных сохранений игроков
- `mk48`: 1 000 кадров обновлений сущностей и рельефа в реальном времени

## Запуск эталонных тестов

Запуск release-эталонных тестов отдельно для Native и Wasm-GC:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Запуск всех проверок кругового кодирования/декодирования и смоук-тестов `@bench`:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Профилирование производительности и генерация графиков

Сборка образцов горячих точек Native Time Profiler (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Экспорт промежуточного текста Wasm-GC (WAT) для анализа инлайнинга и проверок границ:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Локальный предпросмотр или загрузка сравнительных SVG-диаграмм трёх библиотек и обновление документации обзора:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
