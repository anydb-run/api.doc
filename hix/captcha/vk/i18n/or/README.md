# hix/captcha/vk

Redis / Valkey ଉପରେ ଆଧାରିତ ସ୍ଟେଟ୍‌ଲେସ୍ କ୍ଲିକ୍ କ୍ୟାପ୍ଚା ସିଡ୍ ସଂରକ୍ଷଣ ବ୍ୟାକଏଣ୍ଡ।

[captcha](https://github.com/anydb-run/api/tree/main/captcha) ର `Store` ବୈଶିଷ୍ଟ୍ୟକୁ କାର୍ଯ୍ୟାନ୍ୱିତ କରେ; ଜାରି ହୋଇଥିବା ଚ୍ୟାଲେଞ୍ଜର ହେକ୍ସାଡେସିମାଲ୍ ସିଡ୍‌କୁ TTL ସହିତ କୀ ଭାବେ Valkey କିମ୍ବା Redis ରେ ଲେଖେ, ଏବଂ ଯାଞ୍ଚ ସମୟରେ ରିପ୍ଲେ ରୋକିବା ପାଇଁ ଆଟମିକ୍ ଡିଲିଟ୍ କରେ; ଏହା ବହୁ ଇନ୍‌ଷ୍ଟାନ୍ସ ସେବା ଓ Cloudflare Workers ର ସ୍ଟେଟ୍‌ଲେସ୍ ଡିପ୍ଲୟମେଣ୍ଟ ପାଇଁ ଉପଯୁକ୍ତ।

କ୍ୟାପ୍ଚା ମିଡଲୱେୟାର ଓ ଲାଇନ୍ ପ୍ରୋଟୋକଲ୍ ପ୍ୟାକେଜିଂ ପାଇଁ [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) ଦେଖନ୍ତୁ, Valkey କ୍ଲାଏଣ୍ଟ ପାଇଁ [vk](https://github.com/anydb-run/api/tree/main/vk) ଦେଖନ୍ତୁ।

## ବ୍ୟବହାର ଉଦାହରଣ

`moon.pkg` ରେ ଆମଦାନି କରନ୍ତୁ:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

`@vk_client.Executor` କାର୍ଯ୍ୟାନ୍ୱୟନ କରୁଥିବା ଯେକୌଣସି କ୍ଲାଏଣ୍ଟ ଇନ୍‌ଷ୍ଟାନ୍ସ ପାସ୍ କରି ସଂରକ୍ଷଣ ଗଠନ କରନ୍ତୁ ଏବଂ କ୍ୟାପ୍ଚା ସେବାରେ ସଂଯୋଗ କରନ୍ତୁ:

```moonbit
// Valkey କ୍ଲାଏଣ୍ଟ କିମ୍ବା Peer କ୍ଲାଏଣ୍ଟ ବ୍ୟବହାର କରି ସଂରକ୍ଷଣ ଗଠନ କରନ୍ତୁ (ଡିଫଲ୍ଟ କୀ ପ୍ରିଫିକ୍ସ "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## ଇଣ୍ଟରଫେସ୍ ବିବରଣୀ

- `VkCaptchaStore(exec, prefix?)`: `@vk_client.Executor` ଉପରେ ଆଧାରିତ କ୍ୟାପ୍ଚା ସଂରକ୍ଷଣ ଗଠନ କରେ, ଡିଫଲ୍ଟ କୀ ପ୍ରିଫିକ୍ସ `"cap:"`
- `Store::put(seed, ttl_s~)`: `SET <prefix><hex_seed> 1 EX <ttl_s>` କାର୍ଯ୍ୟାନ୍ୱୟନ କରି ଯାଞ୍ଚ ପାଇଁ ପ୍ରତୀକ୍ଷା କରୁଥିବା ସିଡ୍ ଲେଖେ
- `Store::del(seed)`: `DEL <prefix><hex_seed>` କାର୍ଯ୍ୟାନ୍ୱୟନ କରି ସିଡ୍ ବ୍ୟବହାର କରିସାରେ ଏବଂ ତାହା ଥିଲା କି ନାହିଁ ତାହା ଫେରାଏ; ଅଧସ୍ତରୀୟ ଟ୍ରାନ୍ସମିସନ୍ କିମ୍ବା ପ୍ରୋଟୋକଲ୍ ତ୍ରୁଟିଗୁଡ଼ିକୁ ଏକକ ଭାବେ `StoreError` ରେ ରୂପାନ୍ତର କରେ
