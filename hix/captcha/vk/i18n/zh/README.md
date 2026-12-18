# hix/captcha/vk

基于 Redis / Valkey 的无状态点击验证码种子存储后端。

实现 [captcha](https://github.com/anydb-run/api/tree/main/captcha) 的 `Store` 特征，将已签发挑战的十六进制种子以带 TTL 键写入 Valkey 或 Redis，并在核验时执行原子删除防重放，适用于多实例服务与 Cloudflare Workers 无状态部署。

验证码中间件与线协议封装见 [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha)，Valkey 客户端见 [vk](https://github.com/anydb-run/api/tree/main/vk)。

## 使用示例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

传入任意实现 `@vk_client.Executor` 的客户端实例构造存储并接入验证码服务：

```moonbit
// 使用 Valkey 客户端或 Peer 客户端构建存储（默认键前缀为 "cap:"）
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## 接口说明

- `VkCaptchaStore(exec, prefix?)`：构造基于 `@vk_client.Executor` 的验证码存储，默认键前缀为 `"cap:"`
- `Store::put(seed, ttl_s~)`：执行 `SET <prefix><hex_seed> 1 EX <ttl_s>` 写入待核验种子
- `Store::del(seed)`：执行 `DEL <prefix><hex_seed>` 消费种子并返回是否存在，底层传输或协议异常统一转换为 `StoreError`
