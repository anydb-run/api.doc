# demo/cf

ຕົວຢ່າງ backend ທີ່ດຳເນີນການ binary RPC ແລະ ເນັ່ນຕົວກວດສອບ (captcha) ຢູ່ Cloudflare Workers Wasm-GC ໂດຍອີງໃສ່ [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), ແລ້ວໃຊ້ `cloudflare:sockets` ທົດສອບການເຊື່ອມຕໍ່ໂນດ PostgreSQL ແລະ Valkey (ບໍ່ມີການ host ໄຟລ໌ສະຖິດ).

ຄຳຮ້ອງຂໍແບບ dynamic ຖືກສົ່ງຜ່ານ callback bridge ແບບ non-JSPI ເຂົ້າສູ່ MoonBit coroutine, ເພື່ອໃຫ້ການກຳນົດເສັ້ນທາງທຸລະກິດ ແລະ ການ failover ແບບໄຫ່ຍໂນດ ເປັນຄືກັນກັບ native entry point.

ສຳລັບການພັດທະນາ frontend ຮ່ວມກັນ (ເຊັ່ນ `Captcha.hix`), ກະລຸນາ run `bun dev` ຢູ່ `~/rs/any/webc`, ແລ້ວໃຊ້ຮ່ວມກັບ `bun demo/cf/dev.js` ທີ່ລື່ມ port `18762` ໂດຍ default.

## ສະຖາປັດຕະຍະກຳ ແລະ ການນຳໃຊ້ຊ້ຳ

- ຫ້ອງການປັບຕົວສຳລັບການກວດກາຂ້າມເປົ້າໝາຍ [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): ຫໍ່ພັດການວິເຄາະ `PG_URL` ແລະ `VK_URL` ພ້ອມທັງໂລຈິກການກວດກາຫຼາຍໂນດ ເພື່ອໃຫ້ຕົວຢ່າງນີ້ ແລະ [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) ເອີ້ນໃຊ້ຮ່ວມກັນ
- ກາວເຊື່ອມຈຸດເຂົ້າ [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): ໃນຂະນະທີ່ໂມດູລເລີ່ມຕົ້ນຈະລົງທະບຽນ `@cf_sock.init_cf_sockets()`, `@demo_db.register()` ແລະ ໂຮງງານສ້າງເສັ້ນທາງ, ພ້ອມທັງສົ່ງອອກ `cf_on` ແລະ `http_start` ໃຫ້ແກ່ຮາສ
- ຈຸດເຂົ້າ socket bridge [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): ຕິດຕັ້ງ `cloudflare:sockets` ເທິງ pure HTTP bridge, ແລ້ວ [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) ຈະ forward ຄຳຮ້ອງຂໍໄປຍັງ bridge layer ໂດຍກົງ
- ສະກຣິບສາທາລະນະ ແລະ ເຄື່ອງມືຊ່ວຍທົດສອບ: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) ຮັບຜິດຊອບການເຂົ້າລະຫັດ ແລະ ການແຍກຮາກຂອງເຟຣມໄບນາຣີ ພ້ອມທັງການວິເຄາະລາຍການຟັງຊັນ, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) ລວມເອົາໄດເຣັກທໍີເຊີງການເຮັດວຽກຂອງ `workerd`, ສ່ວນ [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) ສະໜອງບໍລິການຈຳລອງໃນທ້ອງຖິ່ນ

## ການປັບປຸງປະສິດທິພາບ ແລະ ຂະໜາດ

- ສັບພະສິບ SIMD128 ແບບແຜ່ນເຂົ້າ: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) ເປີດໃຊ້ [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) ໃນເປົ້າໝາຍ `wasm` ແລະ `wasm-gc`, ໂດຍໃຊ້ສັບພະສິບເວັກເຕີ `@simd` ເພື່ອເລັ່ງການດຶງຂໍ້ມູນໄບຕ໌ໃນບັບເຟີ
- ການກຳນົດລ່ວງໜ້າສຳລັບການປັບປຸງແບບເປັນເອກະພາບ: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) ແລະ [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) ດູແລຊຸດຄຸນສົມບັດທີ່ Cloudflare Workers ຮອງຮັບ, ແລະ [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) ກັບ [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) ຈະເປີດໃຊ້ໂດຍຄ່າເລີ່ມຕົ້ນ
- ການປັບດຸນລະຫວ່າງການຕັດທອນເວີຊັນປ່ອຍອອກ ແລະ ການດີບັກ: ການສ້າງແບບ Release ຈະເປີດໃຊ້ `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` ແລະ `--strip-*` ເພື່ອຕັດອອກສ່ວນດີບັກ; ການສ້າງແບບ Debug ຈະໃຊ້ `-O1 -g` ເພື່ອຮັກສາສັນຍານດີບັກໄວ້, ສະກຣິບຍັງຮອງຮັບການກຳນົດລະດັບການປັບປຸງໃໝ່ດ້ວຍ `--opt`
- ການປັບປຸງສະຕຣິງໃນຂະນະເຊື່ອມຕໍ່: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) ເປີດໃຊ້ `use-js-builtin-string` ແລະ `imported-string-constants`, ຮ່ວມກັບ `wasm_esm_integration_builtins` ເພື່ອຫຼຸດຂະໜາດຂອງສາຍຂົວສະຕຣິງ

## ຄຳອະທິບາຍການກຳນົດຄ່າ

- ຊື່ Worker ເປົ້າໝາຍ: ສົ່ງອອກ `CF_NAME` ໃນໄຟລ໌ທ້ອງຖິ່ນ `demo/cf/conf/cf/CF.js`, ຫຼື ກຳນົດຄ່າໃໝ່ຜ່ານຕົວແປສະພາບແວດລ້ອມ `CF_WORKER_NAME`; ຖ້າບໍ່ໄດ້ກຳນົດຈະກັບໄປໃຊ້ [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- ຂໍ້ມູນຢັ້ງຢືນຂອງອິນເຕີເຟສ: ສົ່ງອອກ `CF_TOKEN` ແລະ `CF_ID` ໃນໄຟລ໌ `~/.config/token/cf.js`
- ການກວດກາຖານຂໍ້ມູນ ແລະ ແຄຊ: ຕັ້ງຄ່າ `PG_URL`, `VK_URL` ໃນ `demo/cf/conf/cf/env.js` ຫຼື ຜ່ານຕົວແປສະພາບແວດລ້ອມ, ສຳລັບໂນດທີ່ເທົ່າທຽມກັນຫຼາຍໂນດໃຫ້ແຍກດ້ວຍຈຸດຄອມພາສາອັງກິດ, [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) ຈະຮັບຮູ້ຄ່າເຫຼົ່ານີ້ເປັນ `secret_text` ເພື່ອອັບໂຫຼດ ແລະ ຜູກໂຍງ

```sh
# ຕົວຢ່າງສາຍເຊື່ອມຕໍ່ຫຼາຍໂນດ
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## ການເຮັດວຽກ ແລະ ການຕິດຕັ້ງ

```sh
# ດຳເນີນການ test ແບບ end-to-end ທີ່ cover demo/native ແລະ demo/cf (ກວດສອບ SIMD128, RPC, captcha ແລະ failover)
bun test ./demo/test.js

# ເປີດ dev server ຂອງ workerd ໃນ local (ລື່ມ http://127.0.0.1:18762 ໂດຍ default)
bun demo/cf/dev.js

# ຄອມໄພລ໌ຜົນງານດ້ວຍລະດັບການປັບປຸງແຕກຕ່າງກັນລະຫວ່າງ Debug ແລະ Release
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# ປະກອບແລະປັບປຸງໃຫ້ດີທີ່ສຸດ, ອັບໂຫຼດຕິດຕັ້ງໄປຍັງ Cloudflare Workers ແລະ ດຳເນີນການກວດສອບໃນສະພາບແວດລ້ອມອອນລາຍ
bun demo/cf/dist.js
```
