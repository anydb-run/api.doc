# demo/cf

[hix/core](https://github.com/anydb-run/api/tree/main/hix/core) ଆଧାରରେ Cloudflare Workers Wasm-GC ରେ ବାଇନାରି RPC ଓ କ୍ୟାପ୍ଚା ଇଣ୍ଟରଫେସ୍ ଚଳାଉଥିବା ବ୍ୟାକଏଣ୍ଡ ଉଦାହରଣ, `cloudflare:sockets` ମାଧ୍ୟମରେ PostgreSQL ଓ Valkey ନୋଡ୍ ଡିଟେକ୍ଟ କରେ (ଷ୍ଟାଟିକ୍ ଫାଇଲ୍ ହୋଷ୍ଟ କରେ ନାହିଁ)।

ଡାଇନାମିକ୍ ଅନୁରୋଧଗୁଡ଼ିକ JSPI-ମୁକ୍ତ କଲ୍‌ବ୍ୟାକ୍ ବ୍ରିଜ୍ ମାଧ୍ୟମରେ MoonBit କୋରୁଟିନ୍‌କୁ ପ୍ରବେଶ କରେ, ନେଟିଭ୍ ଏଣ୍ଟ୍ରି ସହ ସମାନ ବିଜ୍ଞେସ୍ ରାଉଟିଂ ଓ ମଲ୍ଟି-ନୋଡ୍ ଫେଲ୍‌ଓଭର ସମ୍ପାଦନ କରେ।

ଫ୍ରଣ୍ଟଏଣ୍ଡ ଜଏଣ୍ଟ-ଡିବଗ୍ (ଯେପରି `Captcha.hix`) ପାଇଁ `~/rs/any/webc` ରେ `bun dev` ଚଳାନ୍ତୁ, ଡିଫଲ୍ଟରେ `18762` ପୋର୍ଟ ଲିସେନ୍ କରୁଥିବା `bun demo/cf/dev.js` ସହ ବ୍ୟବହାର କରନ୍ତୁ।

## ଆର୍କିଟେକ୍ଚର୍ ଓ ପୁନଃବ୍ୟବହାର

- କ୍ରସ୍-ଟାର୍ଗେଟ୍ ପ୍ରୋବ୍ ଆଡାପ୍ଟେସନ୍ ଲାଇବ୍ରେରି [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): `PG_URL` ଓ `VK_URL` ପାର୍ସିଂ ଏବଂ ମଲ୍ଟି-ନୋଡ୍ ଚିହ୍ନଟ ଲଜିକ୍‌କୁ ଏନ୍‌କ୍ୟାପ୍ସୁଲେଟ୍ କରେ; ଏହାକୁ ଏହି ଉଦାହରଣ ଓ [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) ଉଭୟେ କଲ୍ କରିପାରିବେ
- ଏଣ୍ଟ୍ରି ଗ୍ଲୁ [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): ମଡ୍ୟୁଲ୍ ଆରମ୍ଭକାଳରେ `@cf_sock.init_cf_sockets()`, `@demo_db.register()` ଓ ରାଉଟିଂ ଫ୍ୟାକ୍ଟରୀକୁ ରେଜିଷ୍ଟର୍ କରେ, ଏବଂ ହୋଷ୍ଟକୁ `cf_on` ଓ `http_start` ଏକ୍ସପୋର୍ଟ କରେ
- ସକେଟ୍ ବ୍ରିଜ୍ ଏଣ୍ଟ୍ରି [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): ଶୁଦ୍ଧ HTTP ବ୍ରିଜ୍ ଉପରେ `cloudflare:sockets` ମାଉଣ୍ଟ କରେ, [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) ଅନୁରୋଧଗୁଡ଼ିକୁ ସିଧାସଳଖ ବ୍ରିଜ୍ ଲେୟାର୍‌କୁ ଫରୱାର୍ଡ କରେ
- ସାଧାରଣ ସ୍କ୍ରିପ୍ଟ ଓ ପରୀକ୍ଷଣ ସହାୟତା: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) ବାଇନାରି ଫ୍ରେମ୍ ଏନ୍‌କୋଡିଂ/ଡିକୋଡିଂ ଓ ଫଙ୍କସନ୍ ଚିହ୍ନଟ ପାର୍ସିଂ ପାଇଁ ଦାୟୀ, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) `workerd` ରନ୍‌ଟାଇମ୍ ଡିରେକ୍ଟୋରିକୁ ଗଠନ କରେ, [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) ସ୍ଥାନୀୟ ସିମୁଲେଟେଡ୍ ସେବା ଯୋଗାଏ

## କାର୍ଯ୍ୟଦକ୍ଷତା ଓ ଆକାର ଅପ୍ଟିମାଇଜେସନ୍

- ଇନ୍‌ଲାଇନ୍ SIMD128 ନିର୍ଦ୍ଦେଶ: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) `wasm` ଓ `wasm-gc` ଟାର୍ଗେଟ୍‌ରେ [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) ସକ୍ରିୟ କରେ, ଏବଂ `@simd` ଭେକ୍ଟର ନିର୍ଦ୍ଦେଶ ସାହାଯ୍ୟରେ ବଫର୍ ବାଇଟ୍ ଖୋଜାକୁ ତ୍ୱରାନ୍ୱିତ କରେ
- ସମନ୍ୱିତ ଅପ୍ଟିମାଇଜେସନ୍ ପ୍ରିସେଟ୍: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) ଓ [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) Cloudflare Workers ଦ୍ୱାରା ସମର୍ଥିତ ଫିଚର୍ ସେଟ୍‌କୁ ରକ୍ଷଣାବେକ୍ଷଣ କରେ, ଏବଂ [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) ଓ [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) ଡିଫଲ୍ଟରେ ସକ୍ରିୟ କରେ
- ରିଲିଜ୍ କଟିଂ ଓ ଡିବଗିଂ ସନ୍ତୁଳନ: Release ବିଲ୍ଡରେ `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` ଓ `--strip-*` ସକ୍ରିୟ କରି ଡିବଗ୍ ସେକ୍ସନ୍‌ଗୁଡ଼ିକୁ ହଟାଯାଏ; Debug ବିଲ୍ଡରେ `-O1 -g` ବ୍ୟବହାର କରି ଡିବଗ୍ ସିମ୍ବଲ୍‌ଗୁଡ଼ିକୁ ରଖାଯାଏ, ସ୍କ୍ରିପ୍ଟ `--opt` ଦ୍ୱାରା ଅପ୍ଟିମାଇଜେସନ୍ ସ୍ତରକୁ ଓଭରରାଇଡ୍ କରିବାକୁ ସମର୍ଥନ କରେ
- ଲିଙ୍କ୍ ସମୟରେ ଷ୍ଟ୍ରିଙ୍ଗ୍ ଅପ୍ଟିମାଇଜେସନ୍: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) `use-js-builtin-string` ଓ `imported-string-constants` ସକ୍ରିୟ କରେ, `wasm_esm_integration_builtins` ସହ ମିଶି ଷ୍ଟ୍ରିଙ୍ଗ୍ ବ୍ରିଜ୍‌ର ଆକାର ହ୍ରାସ କରେ

## କନଫିଗରେସନ୍ ବ୍ୟାଖ୍ୟା

- ଟାର୍ଗେଟ୍ Worker ନାମ: ସ୍ଥାନୀୟ `demo/cf/conf/cf/CF.js` ରେ `CF_NAME` ଏକ୍ସପୋର୍ଟ କରନ୍ତୁ, କିମ୍ବା ପରିବେଶ ଚଳ `CF_WORKER_NAME` ଦ୍ୱାରା ଏହାକୁ ଓଭରରାଇଡ୍ କରନ୍ତୁ; କନଫିଗର୍ ନକଲେ [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)କୁ ଡିଫଲ୍ଟ ଭାବେ ବ୍ୟବହାର କରାଯିବ
- ଇଣ୍ଟରଫେସ୍ ପ୍ରମାଣପତ୍ର: `~/.config/token/cf.js` ରେ `CF_TOKEN` ଓ `CF_ID` ଏକ୍ସପୋର୍ଟ କରନ୍ତୁ
- ଡାଟାବେସ୍ ଓ କ୍ୟାସ୍ ଚିହ୍ନଟ: `demo/cf/conf/cf/env.js` କିମ୍ବା ପରିବେଶ ଚଳରେ `PG_URL`, `VK_URL` ସେଟ୍ କରନ୍ତୁ, ଏକାଧିକ ସମମୂଲ୍ୟ ନୋଡ୍‌କୁ ଇଂରାଜୀ କମା ଦ୍ୱାରା ପୃଥକ କରନ୍ତୁ, [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) ଏହାକୁ `secret_text` ଭାବରେ ଚିହ୍ନଟ କରି ଅପଲୋଡ୍ ଓ ବାଇଣ୍ଡ କରିବ

```sh
# ଏକାଧିକ ନୋଡ୍ କନେକ୍ସନ୍ ଷ୍ଟ୍ରିଙ୍ଗ୍ ଉଦାହରଣ
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## ଚାଲୁ ଓ ଡିପ୍ଲୟମେଣ୍ଟ

```sh
# demo/native ଓ demo/cf ଉପରେ ଏଣ୍ଡ-ଟୁ-ଏଣ୍ଡ ପରୀକ୍ଷଣ ଚଳାନ୍ତୁ (SIMD128, RPC, କ୍ୟାପ୍ଚା ଓ ଫେଲ୍‌ଓଭର ଯାଞ୍ଚ କରେ)
bun test ./demo/test.js

# ସ୍ଥାନୀୟ workerd ଡେଭ ସର୍ଭିସ୍ ଆରମ୍ଭ କରନ୍ତୁ (ଡିଫଲ୍ଟରେ http://127.0.0.1:18762 ରେ ଲିସେନ୍ କରେ)
bun demo/cf/dev.js

# Debug ଓ Release ଅପ୍ଟିମାଇଜେସନ୍ ସ୍ତରରେ ପୃଥକ ଭାବେ ବିଲ୍ଡ ଫଳାଫଳ କମ୍ପାଇଲ୍ କରନ୍ତୁ
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# ପ୍ୟାକେଜ୍ ଅପ୍ଟିମାଇଜ୍ କରନ୍ତୁ, Cloudflare Workersକୁ ଅପଲୋଡ୍ ଓ ଡିପ୍ଲୟ କରନ୍ତୁ ଏବଂ ଅନଲାଇନ୍ ଯାଞ୍ଚ ଚଳାନ୍ତୁ
bun demo/cf/dist.js
```
