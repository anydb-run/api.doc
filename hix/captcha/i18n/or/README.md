# hix/captcha

`hix` RPC ସର୍ଭର ପାଇଁ କ୍ଲିକ୍ ଚୟନ କ୍ୟାପ୍ଚା ମିଡଲୱେୟାର ଓ ୱାୟର ପ୍ରୋଟୋକଲ୍ ପ୍ୟାକେଜିଂ।

HTTP ରାଉଟିଂ ମିଡଲୱେୟାର ମାଉଣ୍ଟ କଲାପରେ `POST /captcha` ପ୍ରଶ୍ନ ବଣ୍ଟନ ସ୍ୱୟଂଚାଳିତ ଭାବେ ପରିଚାଳନା କରେ, ଏବଂ RPC ହ୍ୟାଣ୍ଡଲର୍ ଫଙ୍କସନ୍ `extract_captcha` କୁ କଲ୍ କଲାବେଳେ ବ୍ୟାଚ୍ ରିକ୍ୱେଷ୍ଟ ଏକ୍ସଟେନସନ୍ ପେଲୋଡ୍‌ରୁ ବ୍ୟବହାରକାରୀର କ୍ଲିକ୍ କୋଅର୍ଡିନେଟ୍ ଡିକୋଡ୍ କରେ, ଅଧଃସ୍ତ ଯାଞ୍ଚକୁ କଲ୍ କରେ ଏବଂ ବିଫଳ ହେଲେ କିମ୍ବା ଅନୁପସ୍ଥିତ ଥିଲେ ସ୍ୱୟଂଚାଳିତ ଭାବେ ନୂତନ ପ୍ରଶ୍ନ ଓ `Captcha` ସ୍ଥିତି ଫ୍ରେମ୍ ପଠାଏ।

ଅଧଃସ୍ତ କଣିକା କ୍ୟାପ୍ଚା ଇଞ୍ଜିନ୍ ପାଇଁ [captcha](https://github.com/anydb-run/api/tree/main/captcha) ଦେଖନ୍ତୁ, Valkey/Redis ଆଧାରିତ ଷ୍ଟେଟ୍‌ଲେସ୍ ସିଡ୍ ଭଣ୍ଡାରଣ ପାଇଁ [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk) ଦେଖନ୍ତୁ।

## ବ୍ୟବହାର ଉଦାହରଣ

`moon.pkg` ରେ ଆମଦାନି କରନ୍ତୁ:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

କ୍ୟାପ୍ଚା ମିଡଲୱେୟାର ମାଉଣ୍ଟ କରନ୍ତୁ ଏବଂ ସୁରକ୍ଷିତ RPC ଏଣ୍ଡପଏଣ୍ଟରେ ଯାଞ୍ଚ ବାହାର କରନ୍ତୁ:

```moonbit
// ଅଧଃସ୍ତ କ୍ୟାପ୍ଚା ଇନଷ୍ଟାନ୍ସ ଆରମ୍ଭ କରି ମିଡଲୱେୟାର ମାଉଣ୍ଟ କରନ୍ତୁ (ଡିଫଲ୍ଟରେ POST /captcha ଶୁଣେ)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// ମନୁଷ୍ୟ-ଯନ୍ତ୍ର ଯାଞ୍ଚ ଆବଶ୍ୟକ ହେଉଥିବା RPC ଇଣ୍ଟରଫେସ୍ ଭିତରେ ଏକ୍ସଟ୍ରାକ୍ଟର୍ କୁ କଲ୍ କରନ୍ତୁ
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## ଇଣ୍ଟରଫେସ୍ ବିବରଣୀ

### ମିଡଲୱେୟାର ଓ ଏକ୍ସଟ୍ରାକ୍ଟର୍

- `DEFAULT_CAPTCHA_PATH`: ଡିଫଲ୍ଟ ଚ୍ୟାଲେଞ୍ଜ ସୃଷ୍ଟି ରାଉଟ୍ ପାଥ୍ `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: କ୍ଲିକ୍ ଉତ୍ତର ଏକ୍ସଟେନସନ୍ ପେଲୋଡ୍‌ର ସର୍ବାଧିକ ଅନୁମତିପ୍ରାପ୍ତ ବାଇଟ୍ ସଂଖ୍ୟା
- `CaptchaLayer(cap, path?)`: `@srv.Layer` କାର୍ଯ୍ୟକାରୀ କରେ, `POST <path>` କୁ ଅବରୋଧ କରି `icode` ଏନକୋଡେଡ୍ ଚ୍ୟାଲେଞ୍ଜ ଫେରାଏ ଓ `Cache-Control: no-store` ସେଟ୍ କରେ, ସେହିସହ ଡାଉନଷ୍ଟ୍ରିମ୍ RPC ପାଇଁ ଯାଞ୍ଚ ବ୍ୟାକେଣ୍ଡ୍ ଇଞ୍ଜେକ୍ଟ କରେ
- `Captcha()`: କ୍ୟାପ୍ଚା ଉତ୍ତୀର୍ଣ୍ଣ ଚିହ୍ନ ପ୍ରକାର
- `extract_captcha(ctx)`: `ctx.captcha_answer()` ରୁ କ୍ଲିକ୍ ଉତ୍ତର ଡିକୋଡ୍ କରି ଯାଞ୍ଚ କରେ (ଏକ ବ୍ୟାଚ୍‌ରେ ଥରେ ମାତ୍ର ଯାଞ୍ଚ); ଅନୁପସ୍ଥିତ କିମ୍ବା ଯାଞ୍ଚ ବିଫଳ ହେଲେ ନୂତନ ଚ୍ୟାଲେଞ୍ଜ ସୃଷ୍ଟି କରି ଏନକୋଡେଡ୍ ପେଲୋଡ୍ ସହ `Status(Captcha, ...)` ଥ୍ରୋ କରେ

### ୱାୟର ପ୍ରୋଟୋକଲ୍ ଓ ଏନକୋଡିଂ ସହାୟକ

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: ସ୍ଥିର ଦୈର୍ଘ୍ୟ 16 ବାଇଟ୍ କ୍ୟାପ୍ଚା ସିଡ୍ ୱ୍ରାପର୍ ପ୍ରକାର
- `WireKind` / `WireRound` / `WireChallenge`: ଫ୍ରଣ୍ଟଏଣ୍ଡ `Captcha.hix` ସହ ସମନ୍ୱିତ ଚ୍ୟାଲେଞ୍ଜ ୱାୟର ପ୍ରୋଟୋକଲ୍ ୱ୍ରାପର୍, `icode_encode()` ଓ `icode_decode(bytes, limit?)` ସମର୍ଥନ କରେ
- `ClickAnswer`: ଫ୍ରଣ୍ଟଏଣ୍ଡ ଦାଖଲ କରିଥିବା ଉତ୍ତର ୱ୍ରାପର୍, ଯେଉଁଥିରେ `seed` ଓ `clicks` କୋଅର୍ଡିନେଟ୍ ଆରେ ରହିଛି
- `encode_challenge(ch)`: `@captcha.Challenge` କୁ `WireChallenge` ରେ ରୂପାନ୍ତର କରି ବାଇଟ୍‌ରେ ଏନକୋଡ୍ କରେ
- `decode_click_answer(bytes)`: କ୍ଲାଏଣ୍ଟ ଉତ୍ତର ଡିକୋଡ୍ କରି `(seed, Array[@captcha.Click])` ଫେରାଏ
