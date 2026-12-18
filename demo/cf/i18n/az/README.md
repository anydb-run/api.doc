# demo/cf

[hix/core](https://github.com/anydb-run/api/tree/main/hix/core) əsasında Cloudflare Workers Wasm-GC-də işləyən ikili RPC və doğrulama kodu interfeysləri üçün backend nümunəsi; `cloudflare:sockets` vasitəsilə PostgreSQL və Valkey düyünlərinin yoxlanılması (statik fayllar host edilmir).

Dinamik sorğular JSPI olmayan geri çağırma körpüsü vasitəsilə MoonBit korutininə ötürülür və nativ giriş nöqtəsi ilə eyni biznes marşrutlaşdırması və çoxdüyünlü nasazlıqdan keçid mexanizmi təmin olunur.

Frontend birgə sınaqları (məsələn, `Captcha.hix`) üçün `~/rs/any/webc` kataloqunda `bun dev` əmrini işə salın və standart olaraq `18762` portunu dinləyən `bun demo/cf/dev.js` ilə birlikdə istifadə edin.

## Arxitektura və təkrar istifadə

- Çoxməqsədli prob uyğunlaşdırma kitabxanası [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): `PG_URL` və `VK_URL` analizini, eləcə də çoxdüyünlü yoxlama məntiqini qabıqlayır; bu nümunə və [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) tərəfindən birgə çağırılır
- Giriş yapışdırıcısı [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): modul ilkinləşdirilərkən `@cf_sock.init_cf_sockets()`, `@demo_db.register()` və marşrut fabrikini qeydiyyatdan keçirir, həmçinin hosta `cf_on` və `http_start` ixrac edir
- Soket körpüsü giriş nöqtəsi [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): sırf HTTP körpüsü əsasında `cloudflare:sockets` qoşulur və [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) sorğuları birbaşa körpü qatına yönləndirir
- Ümumi skriptlər və test köməkçiləri: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) ikili çərçivələrin kodlaşdırma və açılmasından, eləcə də funksiya identifikatorlarının analizindən cavabdehdir; [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) `workerd` işləmə kataloqunu yığır; [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) lokal simulyasiya xidməti təmin edir

## Performans və həcm optimallaşdırması

- Daxili SIMD128 əmrləri: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) `wasm` və `wasm-gc` hədəflərində [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) modulunu aktivləşdirərək `@simd` vektor əmrləri vasitəsilə bufer baytlarının axtarılmasını sürətləndirir
- Birləşdirilmiş optimallaşdırma parametrləri: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) və [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) Cloudflare Workers tərəfindən dəstəklənən xüsusiyyətlər dəstini idarə edir; [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) və [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) onları standart olaraq aktivləşdirir
- Buraxılış kəsilməsi ilə sınaq arasındakı tarazlıq: Release quruluşu `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` və `--strip-*` ilə sınaq seqmentlərini silir; Debug quruluşu isə sınaq simvollarını saxlamaq üçün `-O1 -g` istifadə edir, skriptlər `--opt` vasitəsilə optimallaşdırma səviyyəsini əvəz etməyə imkan verir
- Linkləmə mərhələsində simvol zənciri optimallaşdırması: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) `use-js-builtin-string` və `imported-string-constants` parametrlərini aktivləşdirir, `wasm_esm_integration_builtins` ilə birlikdə simvol zənciri körpüsünün həcmini azaldır

## Konfiqurasiya qeydləri

- Hədəf Worker adı: lokal `demo/cf/conf/cf/CF.js` faylında `CF_NAME` ixrac edin və ya `CF_WORKER_NAME` mühit dəyişəni ilə əvəz edin; konfiqurasiya edilmədikdə [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js) faylına keçid edilir
- Interfeys etibarlılıq məlumatları: `~/.config/token/cf.js` faylında `CF_TOKEN` və `CF_ID` ixrac edin
- Verilənlər bazası və keşin aşkarlanması: `demo/cf/conf/cf/env.js` faylında və ya mühit dəyişənlərində `PG_URL` və `VK_URL` parametrlərini təyin edin; bir neçə ekvivalent düyün ingilis dilində vergül ilə ayrılmalıdır, [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) bunları `secret_text` kimi tanıyaraq yükləyəcək və bağlayacaq

```sh
# Bir neçə düyünlü əlaqə zənciri nümunəsi
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## İşə salma və yerləşdirmə

```sh
# demo/native və demo/cf nümunələrini əhatə edən ucdan uca sınaqları icra et (SIMD128, RPC, doğrulama kodu və nasazlıqdan keçidi yoxla)
bun test ./demo/test.js

# Yerli workerd inkişaf xidmətini işə sal (standart olaraq http://127.0.0.1:18762 ünvanında dinləyir)
bun demo/cf/dev.js

# Məhsulları müvafiq olaraq Debug və Release optimallaşdırma səviyyələrində kompilyasiya edin
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Paketləşdirin, optimallaşdırın, Cloudflare Workers-a yükləyin və yerləşdirin, sonra onlayn yoxlamaları icra edin
bun demo/cf/dist.js
```
