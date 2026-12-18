# demo/app

କ୍ରସ୍-ଟାର୍ଗେଟ୍ ଫୁଲ୍-ଷ୍ଟାକ୍ ଉଦାହରଣ ଆପ୍ଲିକେସନ୍‌ର ମୁଖ୍ୟ ରାଉଟିଂ ଆସେମ୍ବ୍ଲି ପ୍ୟାକେଜ୍, ଯାହା Native ଓ Cloudflare Workers ରଟାଇମ୍‌ରେ ଚାଲିବାକୁ ସମର୍ଥନ କରେ।

କୋଡ୍ ଜେନେରେଟର୍‌ରୁ ତିଆରି `/todo` ଓ `/probe` RPC ସେବା, ସ୍ୱାସ୍ଥ୍ୟ ଯାଞ୍ଚ ଏଣ୍ଡପଏଣ୍ଟ `/health`, କ୍ଲିକ୍ କ୍ୟାପ୍ଚା, ଡିଭାଇସ୍ Cookie, ଅନୁରୋଧ-ବଡି ଲିମିଟିଂ, CORS, ବାସ୍ତବ IP ପାର୍ସିଂ ଓ ଟ୍ରେସ୍ ଲଗ ମିଡିଉେୟାର୍‌କୁ ଏକୀକୃତ କରେ।

ଉଦାହରଣ ଇଣ୍ଟରଫେସ୍ ସଂଜ୍ଞା ପାଇଁ [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) ଓ [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) ଦେଖନ୍ତୁ; ଜେନେରେଟ୍ କରାଯାଇଥିବା କୋଡ୍ ପାଇଁ [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) ଦେଖନ୍ତୁ।

## ବ୍ୟବହାର ଉଦାହରଣ

`moon.pkg`ରେ ଇମ୍ପୋର୍ଟ କରନ୍ତୁ:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

ରାଉଟିଂ ସେବା ବିଲ୍ଡ କରି ହୋଷ୍ଟ HTTP ସର୍ଭର୍‌ରେ ମାଉଣ୍ଟ କରନ୍ତୁ:

```moonbit
// ଡିଫଲ୍ଟ ମେମୋରି କ୍ୟାପ୍ଚା ସଂରକ୍ଷଣ ବ୍ୟବହାର କରି ସେବା ଇନ୍ଷ୍ଟାନ୍ସ ବିଲ୍ଡ କରନ୍ତୁ
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// ଅଥବା କସ୍ଟମ୍ କ୍ୟାପ୍ଚା ସଂରକ୍ଷଣ ସ୍ପଷ୍ଟ ଭାବେ ପାସ୍ କରନ୍ତୁ (ଉଦାହରଣ @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

ସ୍ୱାସ୍ଥ୍ୟ ଯାଞ୍ଚ, କ୍ୟାପ୍ଚା, ବ୍ୟାଚ୍ RPC, ଷ୍ଟ୍ରିମିଂ ପୁଶ୍ ଓ ପ୍ରୋବ୍ ଇଣ୍ଟରଫେସ୍ ଯାଞ୍ଚ କରିବା ପାଇଁ ସମ୍ପୂର୍ଣ୍ଣ-ଏଣ୍ଡ୍ ଏକୀକୃତ ପରୀକ୍ଷଣ ଚଳାନ୍ତୁ:

```bash
moon test demo/app
```

## ଇଣ୍ଟରଫେସ୍ ବିବରଣୀ

- `DEFAULT_BODY_LIMIT`: ଅନୁରୋଧ-ବଡିର ଡିଫଲ୍ଟ ବାଇଟ୍ ସୀମା, ସ୍ଥିର ଭାବେ 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: ମେମୋରି କ୍ୟାପ୍ଚା ସଂରକ୍ଷଣ ବ୍ୟବହାର କରି ଏକ ସମ୍ପୂର୍ଣ୍ଣ `@srv.Service` ବିଲ୍ଡ କରେ; ବୈଧ ଦୈର୍ଘ୍ୟର ସଲ୍ଟ ଯଦି ଯୋଗାଯାଏ ନାହିଁ ତେବେ ସ୍ୱୟଂଚାଳିତ ଭାବେ ଏକ ଯାଦୃଚ୍ଛିକ ସଲ୍ଟ ତିଆରି କରେ
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: ଯେକୌଣସି `@captcha.Store` କାର୍ଯ୍ୟାନ୍ୱୟନ ଥିବା ସଂରକ୍ଷଣ ବ୍ୟାକଏଣ୍ଡ୍ ବ୍ୟବହାର କରି ରାଉଟିଂ ସେବା ବିଲ୍ଡ କରେ ଏବଂ କ୍ରମାନୁସାରେ ସ୍ୱାସ୍ଥ୍ୟ ଯାଞ୍ଚ, ଜେନେରେଟ୍ RPC ରାଉଟ୍ ଓ `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog`କୁ ମାଉଣ୍ଟ କରେ
- `reset_demo_state()`: ଉଦାହରଣର ମେମୋରିରେ ଥିବା ଟୁ-ଡୁ ସଂରକ୍ଷଣ ଅବସ୍ଥାକୁ ରିସେଟ୍ କରେ (ପରୀକ୍ଷଣ ପୃଥକୀକରଣ ପାଇଁ)
