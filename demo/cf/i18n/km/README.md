# demo/cf

គំរូផ្នែកខាងក្រោយដែលផ្អែកលើ [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) ដើម្បីដំណើរការសៀកខាងប៊ីណារី RPC និងសៀកខាងចំណុចបញ្ជាក់នៅលើ Cloudflare Workers Wasm-GC ហើយប្រើ `cloudflare:sockets` ដើម្បីរកឃើញថ្នាំង PostgreSQL និង Valkey (មិនផ្តល់សេវាឯកសារថេរទេ)។

សំណើរឌីណាមិកត្រូវបានបញ្ជូនតាមរយៈស្ពានការហៅត្រឡប់ដែលមិនមែនជា JSPI ទៅកាន់កូរ៉ូទីន MoonBit ដើម្បីសម្រេចការចាត់ផ្តាំងអាជីវកម្ម និងការប្តូរទៅថ្នាំងផ្សេងពេលមានការខូចខាត ដែលស្រដៀងនឹងច្រកចូលដើម។

សម្រាប់ការសាកល្បងរួមគ្នានៅផ្នែកខាងមុខ (ដូចជា `Captcha.hix`) សូមដំណើរការ `bun dev` នៅ `~/rs/any/webc` ហើយប្រើរួមគ្នានឹង `bun demo/cf/dev.js` ដែលស្តាប់តាមព័រត៍ `18762` ជាធម្មតា។

## ស្ថាបត្យកម្ម និងការយកមកប្រើឡើងវិញ

- បណ្តាញកូដសម្រាប់សាកល្បង និងសម្របតាមគោលដៅផ្សេងៗ [demo/db](https://github.com/anydb-run/api/tree/main/demo/db)៖ បង្រួបបង្រួមការវិភាគ `PG_URL` និង `VK_URL` ព្រមទាំងតក្កវិជ្ជាសាកល្បងថ្នាំងជាច្រើន ដើម្បីឱ្យឧទាហរណ៍នេះ និង [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) អាចហៅប្រើរួមគ្នា
- កូដភ្ជាប់ចំណុចចូល [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt)៖ នៅពេលចាប់ផ្តើមម៉ូឌុល វាចុះបញ្ជី `@cf_sock.init_cf_sockets()`、`@demo_db.register()` និងរោងចក្រដាក់ផ្លូវ ហើយនាំចេញ `cf_on` និង `http_start` ទៅកាន់ប្រព័ន្ធដែលផ្តល់វា
- ច្រកចូលស្ពានសូកេត [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js)៖ ដំឡើង `cloudflare:sockets` លើស្ពាន HTTP សុទ្ធ ហើយ [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) បញ្ជូនសំណើរដោយផ្ទាល់ទៅថ្នាក់ស្ពាន
- ស្គ្រីបរួម និងឧបករណ៍ជំនួយសាកល្បង៖ [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) ទទួលខុសត្រូវលើការកូដ និងដេកូដក្របខណ្ឌប៊ីនារី ព្រមទាំងការវិភាគអត្តសញ្ញាណអនុគមន៍ [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) រៀបចំឌីរ៉ិចទូរីបច្ចុប្បន្នភាព `workerd` ហើយ [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) ផ្តល់សេវាកម្មក្លែងធ្វើនៅម៉ាស៊ីនក្នុងស្រុក

## ការបង្កើនប្រសិទ្ធភាព និងការកាត់បន្ថយទំហំ

- ការបង្កប់បញ្ជា SIMD128 ផ្ទៃក្នុង៖ [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) បើក [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) សម្រាប់គោលដៅ `wasm` និង `wasm-gc` ដើម្បីបង្កើនល្បឿនការស្វែងរកបៃក្នុងប៊ុហ្វឺរដោយប្រើបញ្ជាវ៉ិចទ័រ `@simd`
- ការកំណត់ជាមុនសម្រាប់ការបង្កើនប្រសិទ្ធភាពរួម៖ [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) និង [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) រក្សាបញ្ជីលក្ខណៈពិសេសដែល Cloudflare Workers គាំទ្រ ហើយ [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) និង [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) បើកការកំណត់ទាំងនេះជាធម្មតា
- ការតុល្យភាពរវាងការកាត់បន្ថយនៅពេលចេញផ្សាយ និងការដោះស្រាយកំហុស៖ ការកសាងប្រភេទ Release បើក `--closed-world`、`--type-finalizing`、`--type-merging`、`--optimize-casts`、`--gufa-optimizing`、`-Oz` និង `--strip-*` ដើម្បីដកផ្នែកដោះស្រាយកំហុសចេញ ចំណែកការកសាងប្រភេទ Debug ប្រើ `-O1 -g` ដើម្បីរក្សាសញ្ញាដោះស្រាយកំហុស ហើយស្គ្រីបគាំទ្រការជំនួសកម្រិតបង្កើនប្រសិទ្ធភាពដោយប្រើ `--opt`
- ការបង្កើនប្រសិទ្ធភាពស្ត្រីងនៅពេលភ្ជាប់៖ [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) បើក `use-js-builtin-string` និង `imported-string-constants` រួមជាមួយ `wasm_esm_integration_builtins` ដើម្បីកាត់បន្ថយទំហំស្ពានស្ត្រីង

## ការពន្យល់អំពីការកំណត់

- ឈ្មោះ Worker គោលដៅ៖ នាំចេញ `CF_NAME` ក្នុង `demo/cf/conf/cf/CF.js` នៅម៉ាស៊ីនក្នុងស្រុក ឬជំនួសវាដោយប្រើបរិយាកាសប្រែប្រួល `CF_WORKER_NAME` ប្រសិនបើមិនបានកំណត់ទេ វានឹងត្រឡប់ទៅប្រើ [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- ព័ត៌មានសម្ងាត់សម្រាប់អ៊ីនធឺហ្វេស៖ នាំចេញ `CF_TOKEN` និង `CF_ID` ក្នុង `~/.config/token/cf.js`
- ការស្វែងរកមូលដ្ឋានទិន្នន័យ និងកាស្សេ៖ កំណត់ `PG_URL` និង `VK_URL` នៅក្នុង `demo/cf/conf/cf/env.js` ឬតាមរយៈប្រែប្រួលបរិយាកាស ដោយបំបែកថ្នាំងស្មើភាពច្រើនដោយចំណុចក្រាស់អង់គ្លេស [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) នឹងកំណត់អត្តសញ្ញាណវាជា `secret_text` ហើយភ្ជាប់ការអាប់ឡូត

```sh
# ឧទាហរណ៍ខ្សែភ្ជាប់សម្រាប់ថ្នាំងច្រើន
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## ការដំណើរការ និងការដាក់ឱ្យប្រើប្រាស់

```sh
# ដំណើរការតេស្តពេញលេញដែលគ្របដណ្តប់ demo/native និង demo/cf (ផ្ទៀងផ្ទាត់ SIMD128, RPC, ចំណុចបញ្ជាក់ និងការប្តូរពេលមានការខូចខាត)
bun test ./demo/test.js

# ចាប់ផ្តើមសេវាអភិវឌ្ឍន៍ workerd ក្នុងម៉ាស៊ីន (ស្តាប់តាម http://127.0.0.1:18762 ជាធម្មតា)
bun demo/cf/dev.js

# កុំប៊ីលផលិតផលដោយប្រើកម្រិតបង្កើនប្រសិទ្ធភាព Debug និង Release ដោយឡែកពីគ្នា
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# កុម្ម៉ង់ត៍បង្កើនប្រសិទ្ធភាព អាប់ឡូតដាក់ឱ្យប្រើប្រាស់ទៅ Cloudflare Workers និងដំណើរការការផ្ទៀងផ្ទាត់តាមអ៊ីនធឺណិត
bun demo/cf/dist.js
```
