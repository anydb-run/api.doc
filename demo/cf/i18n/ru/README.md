# demo/cf

Пример бэкенда на базе [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), выполняющий бинарный RPC и интерфейсы Captcha в среде Cloudflare Workers Wasm-GC и обнаруживающий узлы PostgreSQL и Valkey через `cloudflare:sockets` (без хостинга статических файлов).

Динамические запросы через не-JSPI мост обратных вызовов передаются в корутины MoonBit, обеспечивая маршрутизацию бизнес-логики и переключение между несколькими узлами, идентичные нативному входу.

Для совместной отладки фронтенда (например, `Captcha.hix`) запустите `bun dev` в `~/rs/any/webc` в связке с `bun demo/cf/dev.js`, по умолчанию слушающим порт `18762`.

## Архитектура и повторное использование

- Библиотека адаптации кросс-целевых зондов [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): инкапсулирует разбор `PG_URL` и `VK_URL`, а также логику обнаружения нескольких узлов; используется совместно этим примером и [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Входящий связующий код [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): при инициализации модуля регистрирует `@cf_sock.init_cf_sockets()`, `@demo_db.register()` и фабрику маршрутизации, экспортируя в хост `cf_on` и `http_start`
- Точка входа моста сокетов [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): монтирует `cloudflare:sockets` поверх чистого HTTP-моста; запросы напрямую пересылаются в слой моста из [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js)
- Общие скрипты и вспомогательные инструменты тестирования: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) отвечает за кодирование и декодирование бинарных кадров и разбор идентификаторов функций, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) собирает рабочую директорию `workerd`, [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) предоставляет локальные симулированные сервисы

## Оптимизация производительности и размера

- Инлайновые инструкции SIMD128: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) для целей `wasm` и `wasm-gc` включает [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm), ускоряя извлечение байтов из буферов с помощью векторных инструкций `@simd`
- Единый набор оптимизаций: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) и [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) поддерживают набор функций, совместимых с Cloudflare Workers, который по умолчанию включён в [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) и [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js)
- Баланс между урезанием при выпуске и отладкой: сборка Release включает `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` и `--strip-*` для удаления отладочных секций; сборка Debug использует `-O1 -g` для сохранения отладочных символов, а скрипты позволяют переопределять уровень оптимизации через `--opt`
- Оптимизация строк на этапе линковки: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) включает `use-js-builtin-string` и `imported-string-constants` в сочетании с `wasm_esm_integration_builtins` для уменьшения объёма мостов для строк

## Описание конфигурации

- Имя целевого Worker: экспортируйте `CF_NAME` в локальном `demo/cf/conf/cf/CF.js` или переопределите через переменную окружения `CF_WORKER_NAME`; при отсутствии настройки используется [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- Учётные данные интерфейса: экспортируйте `CF_TOKEN` и `CF_ID` в `~/.config/token/cf.js`
- Обнаружение БД и кэша: в файле `demo/cf/conf/cf/env.js` или в переменных окружения задайте `PG_URL` и `VK_URL`; для нескольких равноправных узлов разделяйте их запятыми. Файл [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) распознает их как `secret_text` и загрузит для привязки

```sh
# Пример строки подключения для нескольких узлов
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Запуск и развёртывание

```sh
# Запуск сквозных тестов, покрывающих demo/native и demo/cf (проверка SIMD128, RPC, Captcha и переключения при сбое)
bun test ./demo/test.js

# Запуск локального сервиса workerd для разработки (по умолчанию слушает http://127.0.0.1:18762)
bun demo/cf/dev.js

# Скомпилировать артефакты с уровнями оптимизации Debug и Release соответственно
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Упаковать, оптимизировать, загрузить и развернуть в Cloudflare Workers, затем выполнить онлайн-проверку
bun demo/cf/dist.js
```
