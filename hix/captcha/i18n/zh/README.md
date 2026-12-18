# hix/captcha

面向 `hix` RPC 服务端的点选验证码中间件与线协议封装。

挂载 HTTP 路由中间件后自动处理 `POST /captcha` 题目下发，并在 RPC 处理函数调用 `extract_captcha` 时从批量请求扩展载荷解码用户点击坐标、调用底层核验并在失败或缺失时自动下发新题目与 `Captcha` 状态帧。

底层粒子验证码引擎见 [captcha](https://github.com/anydb-run/api/tree/main/captcha)，基于 Valkey/Redis 的无状态种子存储见 [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk)。

## 使用示例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

挂载验证码中间件并在受保护的 RPC 端点提取校验：

```moonbit
// 初始化底层验证码实例并挂载中间件（默认监听 POST /captcha）
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// 在需要人机核验的 RPC 接口内部调用提取器
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## 接口说明

### 中间件与提取器

- `DEFAULT_CAPTCHA_PATH`：默认的挑战生成路由路径 `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`：点击答案扩展载荷的最大允许字节数
- `CaptchaLayer(cap, path?)`：实现 `@srv.Layer`，拦截 `POST <path>` 返回 `icode` 编码挑战并设置 `Cache-Control: no-store`，同时为下游 RPC 注入核验后端
- `Captcha()`：验证码通过标记类型
- `extract_captcha(ctx)`：从 `ctx.captcha_answer()` 解码点击答案并核验（同批次仅核验一次）；缺失或核验失败时生成新挑战并抛出带编码载荷的 `Status(Captcha, ...)`

### 线协议与编码辅助

- `Seed16(bytes)` / `Seed16::try_new(bytes)`：定长 16 字节验证码种子包装类型
- `WireKind` / `WireRound` / `WireChallenge`：与前端 `Captcha.hix` 对齐的挑战线协议结构体，支持 `icode_encode()` 与 `icode_decode(bytes, limit?)`
- `ClickAnswer`：前端提交的答案结构，包含 `seed` 与 `clicks` 坐标数组
- `encode_challenge(ch)`：将 `@captcha.Challenge` 转换为 `WireChallenge` 并编码为字节
- `decode_click_answer(bytes)`：解码客户端答案并返回 `(seed, Array[@captcha.Click])`
