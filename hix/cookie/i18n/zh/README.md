# hix/cookie

无状态设备 Cookie（默认名 `i`）签发、自动续期与异步用户身份提取中间件。

每个设备标识由 16 字节密码学随机数与 3 字节签发天数编码为 26 字符 base64url 字符串，首次访问自动下发 `HttpOnly` 长效 Cookie，达到续期间隔后自动滚动续期，同时支持按需懒加载用户会话 ID。

如需基于公共后缀列表自动提取可注册域名 eTLD+1 以跨子域共享 Cookie，请搭配 [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl)。

## 使用示例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

配置中间件并在 RPC 处理函数中提取设备与用户身份：

```moonbit
// 构建带用户身份查询回调的中间件
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // 返回 0UL 表示访客，非零表示已登录用户 ID
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// 在 RPC 处理函数中按需提取（同一批次内结果自动缓存）
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## 接口说明

### 中间件与域名策略

- `CookieI()`：构造默认设备 Cookie 中间件（名称 `"i"`、仅当前域名、默认 12 天续期）
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`：构造并挂载异步用户身份解析回调，后者额外接收 `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`：配置 Cookie 名称、域名策略、`Secure` 属性及是否信任 `X-Forwarded-Host`
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`：设置续期间隔与时钟来源
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`：为已有实例设置或替换异步用户身份解析器
- `CookieI::wrap(next)`：实现 `@srv.Layer`，将设备标识与查询回调注入请求属性并按需写入 `Set-Cookie`
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`：定义 Host-Only、固定域名或自定义解析的 `Domain` 策略

### 身份提取与数据类型

- `extract_device(ctx)`：提取当前批次的 `DeviceId`，若未挂载中间件则临时生成新标识
- `extract_guest_uid(ctx)`：调用配置好的查询回调提取 `GuestUid`（未登录为 `0`），并与 `extract_uid` 共享批次内缓存
- `extract_uid(ctx)`：提取已登录用户的 `Uid`，若查询返回 `0` 则抛出 `NeedSignin` 状态错误
- `DeviceId`：提供 `to_bytes()`、`to_base64()`（22 字符路由键）、`is_new()` 与 `is_renewed()`
- `Uid` / `GuestUid`：用户身份包装类型，通过 `val()` 获取 `UInt64` 标识
- `CookieError`：配置校验错误，包含 `BadDomain`、`BadName` 与 `message()`

### 编码与常量辅助

- `b64url_encode(data)` / `b64url_decode(str)`：无填充 base64url 编解码
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`：域名规范化与语法校验辅助函数
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`：Cookie 默认名、默认续期秒数、设备标识字节数与有效期上限常量
