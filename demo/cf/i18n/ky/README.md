# demo/cf

[hix/core](https://github.com/anydb-run/api/tree/main/hix/core) негизинде Cloudflare Workers Wasm-GC чөйрөсүндө бинардык RPC жана капча интерфейсдерин иштетүүчү бэкенд мисалы; `cloudflare:sockets` аркылуу PostgreSQL жана Valkey түйүндөрүн аныктайт (статикалык файлдарды хосттобойт).

Динамикалык сурамдар JSPI эмес колбек көпүрөсү аркылуу MoonBit корутиндасына өтүп, нативдүү кирүү чекити менен бирдей бизнес-маршрутташтырууну жана көп түйүндүү иштен чыгууда резервге өтүүнү камсыздайт.

Фронтендди биргелешип иштетүүдө (мисалы, `Captcha.hix`) `~/rs/any/webc` каталогунда `bun dev` командасын иштетип, демейкиде `18762` портун угуп турган `bun demo/cf/dev.js` менен кошо колдонуңуз.

## Архитектура жана кайра колдонуу

- Ар түрдүү максаттарга ылайыкташтырылган зонддоо китепканасы [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): `PG_URL` жана `VK_URL` талдоо жана көптүк түйүндүү зонддоо логикасын камтыйт, бул мисал менен [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) бирге колдонулат
- Кирүү чекитинин байланыштыруучу коду [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): модуль инициализацияланганда `@cf_sock.init_cf_sockets()`, `@demo_db.register()` жана маршрутташтыруу фабрикасын каттайт, ошондой эле хостко `cf_on` жана `http_start` экспорттойт
- Сокеттик көпүрө кирүү чекити [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): таза HTTP көпүрөсүнө `cloudflare:sockets` модулу кошулган, [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) сурамдарды түздөн-түз көпүрө катмарына жөнөтөт
- Жалпы скрипттер жана тесттик жардамчылар: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) бинардык кадрларды коддоо-декоддоо жана функция белгилерин талдоо боюнча жооптуу, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) `workerd` иштөө каталогун түзөт, [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) жергиликтүү симуляциялык кызматты камсыздайт

## Өндүрүмдүүлүк жана көлөмдү оптималдаштыруу

- Ичинен биргештирилген SIMD128 командалары: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) `wasm` жана `wasm-gc` максаттары үчүн [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) активдештирилет, `@simd` вектордук командаларынын жардамы менен буфердеги байттарды издөөнү тездетет
- Бирдиктүү оптималдаштыруу жөндөөлөрү: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) жана [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) Cloudflare Workers колдогон өзгөчөлүктөр топтомун карманып турат, [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) жана [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) аркылуу демейки түрдө активдештирилет
- Релизди кыскартуу жана отуруштун тең салмактуулугу: Release курулушу `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` жана `--strip-*` параметрлери менен отуруштук бөлүктөрдү алып салат; Debug курулушу `-O1 -g` менен отуруштук символдорду сактайт, скрипт `--opt` аркылуу оптималдаштыруу деңгээлин алмаштырууну колдойт
- Силтеме учурундагы саптарды оптималдаштыруу: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) `use-js-builtin-string` жана `imported-string-constants` параметрлери активдештирилет, `wasm_esm_integration_builtins` менен бирге сап көпүрөсүнүн көлөмүн азайтат

## Жөндөөлөр жөнүндө маалымат

- Максаттуу Worker аты: жергиликтүү `demo/cf/conf/cf/CF.js` файлында `CF_NAME` экспорттолот же `CF_WORKER_NAME` чөйрө өзгөрмөсү аркылуу алмаштырылат; жөндөө берилбесе [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js) файлына кайрылат
- Интерфейстин далилдөө маалыматтары: `~/.config/token/cf.js` файлында `CF_TOKEN` жана `CF_ID` экспорттолот
- Маалымат базасын жана кэшти аныктоо: `demo/cf/conf/cf/env.js` файлында же чөйрө өзгөрмөлөрүндө `PG_URL`, `VK_URL` маанилерин орнотуңуз; бир нече тең деңгээлдеги түйүндөр англисче үтүр менен бөлүнөт, [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) аларды `secret_text` катары таанып, жүктөп байлайт

```sh
# Бир нече түйүндү туташтыруу сабынын мисалы
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Иштетүү жана жайгаштыруу

```sh
# demo/native жана demo/cf каталогдорун камтыган учтан-учка тесттерди иштетүү (SIMD128, RPC, капча жана иштен чыгууда резервге өтүүнү текшерүү)
bun test ./demo/test.js

# Жергиликтүү workerd иштеп чыгуу кызматын иштетүү (демейкиде http://127.0.0.1:18762 портун угат)
bun demo/cf/dev.js

# Продуктуларды Debug жана Release оптималдаштыруу деңгээлдеринде өз-өзүнчө компиляциялоо
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Оптималдап таңгактоо, Cloudflare Workers'ко жүктөп жайгаштыруу жана онлайн текшерүүнү иштетүү
bun demo/cf/dist.js
```
