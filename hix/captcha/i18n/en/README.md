# hix/captcha

A click-to-verify captcha middleware and wire-protocol wrapper for `hix` RPC servers.

Once the HTTP routing middleware is mounted, it automatically handles `POST /captcha` challenge delivery. When an RPC handler invokes `extract_captcha`, it decodes user click coordinates from the batch request extension payload, calls the underlying verification engine, and automatically issues a new challenge with a `Captcha` status frame on failure or missing data.

See the [captcha](https://github.com/anydb-run/api/tree/main/captcha) module for the underlying particle captcha engine, and [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk) for the Valkey/Redis-based stateless seed storage.

## Usage Examples

Import in `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Mount the captcha middleware and extract/verify at protected RPC endpoints:

```moonbit
// Initialize the underlying captcha instance and mount the middleware (listens on POST /captcha by default)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Invoke the extractor inside RPC handlers that require human verification
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## API Reference

### Middleware & Extractor

- `DEFAULT_CAPTCHA_PATH`: Default challenge-generation route path `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: Maximum allowed byte size for the click-answer extension payload
- `CaptchaLayer(cap, path?)`: Implements `@srv.Layer`, intercepts `POST <path>` to return an `icode`-encoded challenge and sets `Cache-Control: no-store`, while injecting the verification backend for downstream RPC
- `Captcha()`: Marker type indicating captcha verification passed
- `extract_captcha(ctx)`: Decodes the click answer from `ctx.captcha_answer()` and verifies it (verified only once per batch); on missing data or verification failure, generates a new challenge and throws `Status(Captcha, ...)` with an encoded payload

### Wire Protocol & Encoding Helpers

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: Fixed-length 16-byte captcha seed wrapper type
- `WireKind` / `WireRound` / `WireChallenge`: Challenge wire-protocol structs aligned with the frontend `Captcha.hix`, supporting `icode_encode()` and `icode_decode(bytes, limit?)`
- `ClickAnswer`: Answer structure submitted by the frontend, containing `seed` and `clicks` coordinate array
- `encode_challenge(ch)`: Converts `@captcha.Challenge` to `WireChallenge` and encodes it as bytes
- `decode_click_answer(bytes)`: Decodes the client answer and returns `(seed, Array[@captcha.Click])`
