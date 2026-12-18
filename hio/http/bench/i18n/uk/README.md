# http/bench

Базові компоненти протоколу HTTP, конвеєр проміжного програмного забезпечення та набір мікробенчмарків конвеєрних сервісів HTTP/1.1, що вимірюють час розбору заголовків запитів, маршрутизації та обробки з'єднань у пам'ятному конвеєрі.

Включає [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) і [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); порівняння з реальним TCP у замкненому контурі див. у [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Як запустити

Запустіть мікробенчмарк HTTP на рівні пам'яті в середовищі Native або Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Запустіть одним кроком мікробенчмарки Native та Wasm-GC, а також контрольний тест TCP у замкненому контурі:

```bash
bun ./http/bench/script/run.js
```

## Показники оцінювання

- `headers_get_set_64`: нечутливі до регістру операції пошуку, встановлення та видалення в `Headers`
- `cookie_get_multi_64`: `@base.cookie_get` витягує задане поле з заголовка запиту `Cookie`, що містить кілька пар ключ–значення
- `router_mw_put_16`: маршрутизація запиту `PUT` у `Router` через стек проміжного ПЗ `Cors`, `RealIp` і `TraceLog`
- `h1_pipe_get_20` / `h1_pipe_put_10`: обробка конвеєрних запитів `GET` та `PUT` HTTP/1.1 у `@h1.serve_conn` через пам'ятний конвеєр
