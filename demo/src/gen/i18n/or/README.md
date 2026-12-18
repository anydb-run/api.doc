# demo/app/gen

[hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) ଦ୍ୱାରା ଉଦାହରଣ ଆପ୍ଲିକେସନ୍ ପାଇଁ ସ୍ୱୟଂଚାଳିତ ଭାବେ ସଂକଳିତ RPC ରାଉଟ୍ ବିତରଣ ଓ ପାରାମିଟର ଏଣକୋଡିଂ/ଡିକୋଡିଂ ଗ୍ଲୁ ପ୍ୟାକେଜ୍; କୃପାକରି ହାତରେ ସମ୍ପାଦନା କରନ୍ତୁ ନାହିଁ।

[demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) ଏବଂ [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) ର ସମସ୍ତ ସାର୍ବଜନିକ ଆସିଙ୍କ୍ରୋନସ୍ ଫଙ୍କସନ୍ ସଂକଳନ କରି, ସ୍ଥିର ସଂଖ୍ୟାତ୍ମକ ଫଙ୍କସନ୍ ID କନଷ୍ଟାଣ୍ଟ, ସର୍ଭର୍ ଏଣ୍ଡପଏଣ୍ଟ୍ ଆଡାପ୍ଟର ଏବଂ ଗୋ-କ୍ଲିକ୍ ମାଉଣ୍ଟ୍ ଫଙ୍କସନ୍ ପ୍ରଦାନ କରେ।

## ପୁନଃ ସଂକଳନ

`demo/app/api` ଅଧୀନରେ ଥିବା ଇଣ୍ଟରଫେସ୍ ଡିଫିନିସନ୍ ପରିବର୍ତ୍ତନ କରିବା ପରେ, କୋଡ୍ ଜେନେରେଟର ଚାଳିତ କରି ଏହି ପ୍ୟାକେଜ୍ ଏବଂ ଫ୍ରଣ୍ଟେଣ୍ଡ୍ ଡିକ୍ଲେରେସନ୍କୁ ରିଫ୍ରେସ୍ କରନ୍ତୁ:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## ନିର୍ଗତ ଇଣ୍ଟରଫେସ୍

- `mount(router, cfg?)`: `PUT /todo` ଏବଂ `PUT /probe` ରାଉଟ୍‌ଗୁଡ଼ିକୁ `@srv.Router` ରେ ମାଉଣ୍ଟ୍ କରି ରାଉଟରକୁ ଫେରାଇ ଦିଏ
- `todo_service(cfg?)` / `probe_service(cfg?)`: ଯଥାକ୍ରମେ ପ୍ରତ୍ୟେକ ଗ୍ରୁପ୍ ପାଇଁ ସମ୍ପୃକ୍ତ `@core.RpcService` ଇନ୍ଷ୍ଟାନ୍ସ୍ ତିଆରି କରେ
- `TodoHandler` / `ProbeHandler`: `@core.RpcHandler` ବ୍ୟବହାର କରୁଥିବା ଷ୍ଟାଟିକ୍ ଡିଷ୍ଟ୍ରିବ୍ୟୁଟର ଟାଇପ୍
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: ପ୍ରତ୍ୟେକ ରିମୋଟ୍ ପ୍ରୋସିଜରର ସମ୍ପୃକ୍ତ `UInt32` ଫଙ୍କସନ୍ ID କନଷ୍ଟାଣ୍ଟ
