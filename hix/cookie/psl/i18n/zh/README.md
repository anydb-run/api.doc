# hix/cookie/psl

基于公共后缀列表的可注册域名解析与 Cookie 域名策略扩展。

基于内置规则库剥离多级公共后缀并校验端口与非法字符，为 [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) 提供跨子域自动共享 Cookie 的 `CookieDomain` 策略。

## 使用示例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

自动提取请求的可注册域名并共享设备 Cookie：

```moonbit
// 自动将 api.example.com.cn 的 Cookie Domain 设为 example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// 单独解析并校验可注册域名
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## 接口说明

- `auto_tld()`：返回按请求域名动态计算可注册域名 eTLD+1 的 `@cookie.CookieDomain` 策略，遇到单标签域名、IP 或纯公共后缀时回退为 Host-Only
- `fixed(domain)`：校验输入是否为合法且非公共后缀的可注册域名，通过后构造固定 `@cookie.CookieDomain`，否则抛出 `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`：解析规范化主机名（去除端口、末尾点并转为小写）对应的 eTLD+1，若输入为 IP、localhost、纯公共后缀或语法非法则返回 `None`
