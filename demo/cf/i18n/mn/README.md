# demo/cf

[hix/core](https://github.com/anydb-run/api/tree/main/hix/core)-д суурьласан, Cloudflare Workers Wasm-GC дээр ажилладаг хоёртын RPC болон баталгаажуулалтын кодын интерфэйсийн ар талын жишээ, мөн `cloudflare:sockets` ашиглан PostgreSQL болон Valkey зангилааг илрүүлнэ (статик файлыг хостлохгүй).

Динамик хүсэлтүүд JSPI-ээс гаднах callback гүүрээр дамжин MoonBit корутинад орж, уугуул оролтынхтой ижил бизнесийн маршрутизаци болон олон зангилааны алдааны шилжилтийг хэрэгжүүлнэ.

Урд талын хамтарсан тохируулга (жишээлбэл `Captcha.hix`) хийхдээ `~/rs/any/webc` дотор `bun dev`-ийг ажиллуулж, мөрдөөд `18762` портоор анхдагч сонсож буй `bun demo/cf/dev.js`-ийг ашиглана уу.

## Архитектур ба дахин ашиглалт

- Олон байрлалд зориулсан зонд тохируулах сан [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): `PG_URL` ба `VK_URL`-ийн задлал, олон зангилааны илрүүлэлтийн логикийг багцсан; энэ жишээ болон [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) хамтран дуудах
- Эхлэлийн холбогч код [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): модуль анхдагч үед `@cf_sock.init_cf_sockets()`, `@demo_db.register()` болон маршрутын үйлдвэрийг бүртгэж, хостод `cf_on` ба `http_start`-ийг гаргаж өгнө
- Сокет гүүрний оролт [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): Цэвэр HTTP гүүрний суурин дээр `cloudflare:sockets`-ыг холбож, [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) хүсэлтүүдийг шууд гүүрний давхарга руу шилжүүлнэ
- Нийтлэг скрипт болон тестийн туслах хэрэгслүүд: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) бинари фреймийн кодчлол, задлал болон функцийн таних тэмдгийн задлалыг хариуцна; [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) `workerd`-ийн ажиллах каталогийг угсрана; [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) локал загварчилсан үйлчилгээг хангана

## Гүйцэтгэл ба хэмжээний оновчлол

- Дотроо оруулсан SIMD128 заавар: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) нь `wasm` болон `wasm-gc` байрлалд [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm)-ийг идэвхжүүлж, `@simd` вектор заавараар буферийн байт хайлтыг хурдасгана
- Нэгдсэн оновчлолын урьдчилсан тохиргоо: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) болон [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) нь Cloudflare Workers-ийн дэмждэг онцлогийн багцыг хадгалж, [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) болон [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) анхнаас идэвхжүүлнэ
- Нийтлэлтийн цэгцлэлт ба засварчлалын тэнцвэр: Release бүтээгдэхүүнд `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` болон `--strip-*`-ийг идэвхжүүлж засварчлалын хэсгүүдийг хасна; Debug бүтээгдэхүүнд `-O1 -g` ашиглан засварчлалын тэмдэглэгээг хадгалж, скрипт `--opt`-ээр оновчлолын түвшнийг давж тохируулна
- Холбох үеийн мөрний оновчлол: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) нь `use-js-builtin-string` болон `imported-string-constants`-ийг идэвхжүүлж, `wasm_esm_integration_builtins`-тэй хамтран мөрний гүүрний хэмжээг багасгана

## Тохиргооны тайлбар

- Байрлалын Worker-ийн нэр: локал `demo/cf/conf/cf/CF.js`-д `CF_NAME`-ийг гаргаж өгөх, эсвэл орчны хувьсагч `CF_WORKER_NAME`-ээр давж тохируулах боломжтой; тохируулаагүй үед [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)-д буцаж ашиглана
- Интерфейсийн баталгаажуулалтын мэдээлэл: `~/.config/token/cf.js`-д `CF_TOKEN` ба `CF_ID`-ийг гаргаж өгнө
- Өгөгдлийн сан болон кэшийг илрүүлэх: `demo/cf/conf/cf/env.js` дотор эсвэл орчны хувьсагчаар `PG_URL`, `VK_URL`-ийг тохируулна. Олон тэнцүү зангилааг англи таслалаар тусгаарлана. [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) нь тэдгээрийг `secret_text` гэж таньж, байршуулан холбоно

```sh
# Олон зангилаатай холболтын мөрний жишээ
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Ажиллуулах ба байршуулах

```sh
# demo/native болон demo/cf-ийг хамарсан эцсээс эхлээд эцэс хүртэлх тестийг гүйцэтгэнэ (SIMD128, RPC, баталгаажуулалтын код болон алдааны шилжилтийг шалгана)
bun test ./demo/test.js

# Локал workerd хөгжүүлэлтийн серверийг ажиллуулна (анхдагчаар http://127.0.0.1:18762 дээр сонсоно)
bun demo/cf/dev.js

# Бүтээгдэхүүнийг Debug ба Release оновчлолын түвшнээр тус тусад нь компайл хийх
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Багцлан оновчлоод, Cloudflare Workers руу байршуулж, онлайн шалгалтыг ажиллуулах
bun demo/cf/dist.js
```
