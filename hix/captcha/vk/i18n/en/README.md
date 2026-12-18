# hix/captcha/vk

Stateless click CAPTCHA seed storage backend based on Redis / Valkey.

Implements the `Store` trait of [captcha](https://github.com/anydb-run/api/tree/main/captcha), writing issued challenge hex seeds as TTL keys to Valkey or Redis, and performing atomic deletion during verification to prevent replay. Suitable for multi-instance services and stateless deployments on Cloudflare Workers.

For the CAPTCHA middleware and wire protocol, see [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha); for the Valkey client, see [vk](https://github.com/anydb-run/api/tree/main/vk).

## Usage Example

Import in `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Pass any client instance implementing `@vk_client.Executor` to construct the storage and integrate with the CAPTCHA service:

```moonbit
// Construct storage using the Valkey client or Peer client (default key prefix is "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Interface Reference

- `VkCaptchaStore(exec, prefix?)`: Constructs a CAPTCHA storage backed by `@vk_client.Executor`, with a default key prefix of `"cap:"`
- `Store::put(seed, ttl_s~)`: Executes `SET <prefix><hex_seed> 1 EX <ttl_s>` to write a seed awaiting verification.
- `Store::del(seed)`: Executes `DEL <prefix><hex_seed>` to consume the seed and return whether it existed; any underlying transport or protocol exceptions are uniformly converted into `StoreError`.
