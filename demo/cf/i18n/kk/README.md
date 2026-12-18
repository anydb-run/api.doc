# demo/cf

[hix/core](https://github.com/anydb-run/api/tree/main/hix/core) негізінде Cloudflare Workers Wasm-GC ортасында бинарлық RPC және тексеру коды интерфейстерінің бэкэнд мысалы; `cloudflare:sockets` арқылы PostgreSQL және Valkey түйіндерін анықтау (статикалық файлдарды хосттамайды).

Динамикалық сұраулар JSPI-ге жатпайтын коллбек-көпір арқылы MoonBit корутиндеріне өтіп, нативті кіріспен сәйкес келетін бизнес-маршруттауды және бірнеше түйін арасындағы сәтсіздіктен ауысуды қамтамасыз етеді.

Фронтендті бірге сынау (мысалы, `Captcha.hix`) үшін `~/rs/any/webc` каталогында `bun dev` іске қосып, әдетте `18762` портында тыңдалатын `bun demo/cf/dev.js` қосып пайдаланыңыз.

## Архитектура мен қайта пайдалану

- Әртүрлі нысандарға арналған зондтау адаптациясы кітапханасы [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): `PG_URL` мен `VK_URL` мәндерін талдау және бірнеше түйінді анықтау логикасын қаптап, осы мысал мен [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) бірлесіп пайдалана алады
- Кіру нүктесінің байланыстырушы коды [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): модуль іске қосылғанда `@cf_sock.init_cf_sockets()`, `@demo_db.register()` және бағдарламалау зауытын тіркейді, сондай-ақ хостқа `cf_on` мен `http_start` функцияларын экспорттайды
- Сокеттік көпір кірісі [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): таза HTTP көпірі негізінде `cloudflare:sockets` модулін қосып, [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) сұрауларды тікелей көпір қабатына жөнелтеді
- Ортақ скрипттер мен тестілеуге арналған көмекші құралдар: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) бинарлық кадрларды кодтау-кодтан шығару мен функция белгілерін талдауға жауапты, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) `workerd` іске қосу каталогын құрастырады, ал [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) жергілікті модельденген қызмет ұсынады

## Өнімділік пен көлемді оңтайландыру

- Ішке енгізілген SIMD128 нұсқаулары: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) `wasm` және `wasm-gc` нысандары үшін [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) модулін іске қосып, `@simd` векторлық нұсқаулары арқылы буфердегі байттарды іздеуді жеделдетеді
- Бірыңғай оңтайландыру баптаулары: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) мен [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) Cloudflare Workers қолдайтын ерекшеліктер жиынын ұстайды, ал [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) және [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) оларды әдепкі бойында іске қосады
- Жариялау кезіндегі қысқарту мен іздестірудің тепе-теңдігі: Release құрастыруы `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` және `--strip-*` параметрлерін іске қосып, іздестіру деректерін алып тастайды; Debug құрастыруы `-O1 -g` параметрлерін пайдаланып, іздестіру белгілерін сақтайды, ал скрипт `--opt` арқылы оңтайландыру деңгейін ауыстыруға мүмкіндік береді
- Сілтеу кезіндегі жолдарды оңтайландыру: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) `use-js-builtin-string` пен `imported-string-constants` параметрлерін іске қосып, `wasm_esm_integration_builtins` модулімен бірге жолдар көпірінің көлемін азайтады

## Баптауларға қатысты түсіндірме

- Нысан Worker атауы: жергілікті `demo/cf/conf/cf/CF.js` файлында `CF_NAME` экспортылады немесе `CF_WORKER_NAME` орта айнымалысы арқылы ауыстырылады; бапталмаса, [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js) файлына қайтарылады
- Интерфейс анықтауыштары: `~/.config/token/cf.js` файлында `CF_TOKEN` мен `CF_ID` экспортылады
- Дерекқор мен кэшті анықтау: `demo/cf/conf/cf/env.js` файлында немесе орта айнымалылары арқылы `PG_URL`, `VK_URL` мәндерін баптаңыз, бірнеше тең дәрежелі түйіндерді ағылшынша үтірмен бөліңіз, [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) оларды `secret_text` ретінде анықтап, байланыстыру үшін жүктейді

```sh
# Бірнеше түйінге қосылу жолының мысалы
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Іске қосу және орналастыру

```sh
# demo/native және demo/cf нұсқаларын қамтитын қиылыс тестілеуді орындау (SIMD128, RPC, тексеру коды және сәтсіздіктен ауысу тексеріледі)
bun test ./demo/test.js

# Жергілікті workerd даму қызметін іске қосу (әдетте http://127.0.0.1:18762 мекенжайында тыңдалады)
bun demo/cf/dev.js

# Өнімді тиісінше Debug және Release оңтайландыру деңгейлерімен компиляциялау
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Оңтайландырып пакеттеу, Cloudflare Workers платформасына жүктеп орналастыру және онлайн тексеруді орындау
bun demo/cf/dist.js
```
