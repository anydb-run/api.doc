# hix/captcha

`hix` RPC ਸਰਵਰ ਲਈ ਕਲਿੱਕ-ਚੋਣ ਕੈਪਚਾ ਮਿਡਲਵੇਅਰ ਅਤੇ ਵਾਇਰ ਪ੍ਰੋਟੋਕੋਲ ਫ਼ਰੈਮਵਰਕ।

HTTP ਰੂਟਿੰਗ ਮਿਡਲਵੇਅਰ ਮਾਊਂਟ ਕਰਨ ਤੋਂ ਬਾਅਦ ਇਹ ਆਪਣੇ ਆਪ `POST /captcha` ਰਾਹੀਂ ਸਵਾਲ ਭੇਜਦਾ ਹੈ, ਅਤੇ ਜਦੋਂ RPC ਪ੍ਰੋਸੈਸਿੰਗ ਫੰਕਸ਼ਨ `extract_captcha` ਨੂੰ ਕਾਲ ਕਰਦਾ ਹੈ ਤਾਂ ਇਹ ਬੈਚ ਰਿਕਵੈਸਟ ਦੇ ਐਕਸਟੈਂਸ਼ਨ ਪੇਲੋਡ ਤੋਂ ਯੂਜ਼ਰ ਦੇ ਕਲਿੱਕ ਕੋਆਰਡੀਨੇਟ ਡੀਕੋਡ ਕਰਦਾ ਹੈ, ਹੇਠਲੇ ਪੱਧਰ ਦੀ ਜਾਂਚ ਕਾਲ ਕਰਦਾ ਹੈ, ਅਤੇ ਅਸਫਲਤਾ ਜਾਂ ਡਾਟਾ ਗੁੰਮ ਹੋਣ ਦੀ ਸਥਿਤੀ ਵਿੱਚ ਆਪਣੇ ਆਪ ਨਵਾਂ ਸਵਾਲ ਅਤੇ `Captcha` ਸਟੇਟਸ ਫ੍ਰੇਮ ਭੇਜਦਾ ਹੈ।

ਹੇਠਲੇ ਪੱਧਰ ਦੇ ਪਾਰਟੀਕਲ ਕੈਪਚਾ ਇੰਜਣ ਲਈ [captcha](https://github.com/anydb-run/api/tree/main/captcha) ਵੇਖੋ; Valkey/Redis ’ਤੇ ਆਧਾਰਿਤ ਸਟੇਟਲੈੱਸ ਸੀਡ ਸਟੋਰੇਜ ਲਈ [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk) ਵੇਖੋ।

## ਵਰਤੋਂ ਦੀ ਉਦਾਹਰਨ

`moon.pkg` ਵਿੱਚ ਇਸਨੂੰ ਇੰਪੋਰਟ ਕਰੋ:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

ਕੈਪਚਾ ਮਿਡਲਵੇਅਰ ਮਾਊਂਟ ਕਰੋ ਅਤੇ ਸੁਰੱਖਿਅਤ RPC ਐਂਡਪੋਇੰਟਾਂ ’ਤੇ ਜਾਂਚ ਕੱਢੋ:

```moonbit
// ਹੇਠਲੇ ਪੱਧਰ ਦੇ ਕੈਪਚਾ ਇੰਸਟੈਂਸ ਨੂੰ ਇਨੀਸ਼ੀਅਲਾਈਜ਼ ਕਰੋ ਅਤੇ ਮਿਡਲਵੇਅਰ ਮਾਊਂਟ ਕਰੋ (ਡਿਫਾਲਟ ਤੌਰ ’ਤੇ POST /captcha ਸੁਣਦਾ ਹੈ)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// ਜਿਨ੍ਹਾਂ RPC ਇੰਟਰਫੇਸਾਂ ਨੂੰ ਮਨੁੱਖ-ਮਸ਼ੀਨ ਜਾਂਚ ਦੀ ਲੋੜ ਹੈ, ਉਨ੍ਹਾਂ ਦੇ ਅੰਦਰ ਐਕਸਟ੍ਰੈਕਟਰ ਨੂੰ ਕਾਲ ਕਰੋ
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## ਇੰਟਰਫੇਸ ਵੇਰਵਾ

### ਮਿਡਲਵੇਅਰ ਅਤੇ ਐਕਸਟ੍ਰੈਕਟਰ

- `DEFAULT_CAPTCHA_PATH`: ਚੈਲੈਂਜ ਬਣਾਉਣ ਲਈ ਡਿਫਾਲਟ ਰੂਟ ਪਾਥ `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: ਕਲਿੱਕ ਜਵਾਬ ਦੇ ਐਕਸਟੈਂਸ਼ਨ ਪੇਲੋਡ ਲਈ ਵੱਧ ਤੋਂ ਵੱਧ ਅਨੁਮਤ ਬਾਈਟਾਂ ਦੀ ਗਿਣਤੀ
- `CaptchaLayer(cap, path?)`: `@srv.Layer` ਨੂੰ ਲਾਗੂ ਕਰਦਾ ਹੈ, `POST <path>` ਨੂੰ ਇੰਟਰਸੈਪਟ ਕਰਕੇ `icode` ਕੋਡਿੰਗ ਵਾਲਾ ਚੈਲੈਂਜ ਵਾਪਸ ਕਰਦਾ ਹੈ ਅਤੇ `Cache-Control: no-store` ਸੈੱਟ ਕਰਦਾ ਹੈ; ਨਾਲ ਹੀ ਡਾਊਨਸਟ੍ਰੀਮ RPC ਲਈ ਜਾਂਚ ਬੈਕਐਂਡ ਇੰਜੈਕਟ ਕਰਦਾ ਹੈ
- `Captcha()`: ਕੈਪਚਾ ਪਾਸ ਮਾਰਕਰ ਟਾਈਪ
- `extract_captcha(ctx)`: `ctx.captcha_answer()` ਤੋਂ ਕਲਿੱਕ ਜਵਾਬ ਡੀਕੋਡ ਕਰਕੇ ਜਾਂਚ ਕਰਦਾ ਹੈ (ਇੱਕੋ ਬੈਚ ਵਿੱਚ ਸਿਰਫ਼ ਇੱਕ ਵਾਰ ਜਾਂਚ); ਜਵਾਬ ਗੁੰਮ ਹੋਣ ਜਾਂ ਜਾਂਚ ਅਸਫਲ ਹੋਣ ’ਤੇ ਨਵਾਂ ਚੈਲੈਂਜ ਬਣਾਉਂਦਾ ਹੈ ਅਤੇ ਕੋਡਿੰਗ ਵਾਲੇ ਪੇਲੋਡ ਸਮੇਤ `Status(Captcha, ...)` ਥ੍ਰੋ ਕਰਦਾ ਹੈ

### ਵਾਇਰ ਪ੍ਰੋਟੋਕੋਲ ਅਤੇ ਕੋਡਿੰਗ ਸਹਾਇਤਾ

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: 16 ਬਾਈਟ ਲੰਬਾਈ ਵਾਲੇ ਕੈਪਚਾ ਸੀਡ ਨੂੰ ਪੈਕ ਕਰਨ ਵਾਲਾ ਟਾਈਪ
- `WireKind` / `WireRound` / `WireChallenge`: ਫਰੰਟਐਂਡ `Captcha.hix` ਨਾਲ ਮੇਲ ਖਾਂਦੇ ਚੈਲੈਂਜ ਵਾਇਰ ਪ੍ਰੋਟੋਕੋਲ ਸਟਰਕਚਰ; `icode_encode()` ਅਤੇ `icode_decode(bytes, limit?)` ਦਾ ਸਮਰਥਨ ਕਰਦੇ ਹਨ
- `ClickAnswer`: ਫਰੰਟਐਂਡ ਵੱਲੋਂ ਭੇਜੇ ਜਾਣ ਵਾਲੇ ਜਵਾਬ ਦਾ ਸਟਰਕਚਰ, ਜਿਸ ਵਿੱਚ `seed` ਅਤੇ `clicks` ਕੋਆਰਡੀਨੇਟ ਐਰੇ ਸ਼ਾਮਲ ਹਨ
- `encode_challenge(ch)`: `@captcha.Challenge` ਨੂੰ `WireChallenge` ਵਿੱਚ ਬਦਲ ਕੇ ਬਾਈਟਾਂ ਵਿੱਚ ਕੋਡ ਕਰਦਾ ਹੈ
- `decode_click_answer(bytes)`: ਕਲਾਇੰਟ ਦੇ ਜਵਾਬ ਨੂੰ ਡੀਕੋਡ ਕਰਕੇ `(seed, Array[@captcha.Click])` ਵਾਪਸ ਕਰਦਾ ਹੈ
