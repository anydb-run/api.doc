# psl

纯 MoonBit 实现的 ICANN 公共后缀列表查询库，支持 Native、Wasm-GC、Wasm 与 JS 目标。

通过编译期生成的扁平化逆序标签前缀树字节表实现零初始化开销查询，用于提取可注册主域名、判定公共后缀及校验 Cookie 作用域，支持通配符、例外规则、国际化域名与零拷贝字节切片。

## 使用示例

```moonbit
// 提取可注册主域名与公共后缀
let root = @psl.domain_str("sub.api.example.co.uk") // Some("example.co.uk")
let suf = @psl.suffix_str("sub.api.example.co.uk") // Some("co.uk")
let is_pub = @psl.is_public_suffix("co.uk") // true

// 从主机端口或完整 URL 中提取主域名
let host_dom = @psl.host_port_tld("api.example.com.cn:8443") // "example.com.cn"
let url_dom = @psl.url_tld("https://sub.example.co.uk:443/a/b?x=1") // "example.co.uk"

// 严格模式提取，适用于 Set-Cookie Domain 校验（拒绝 IP 与 localhost）
let cookie_dom = @psl.registrable("api.example.com.cn") // Some("example.com.cn")

// 零拷贝字节切片查询
if @psl.domain_bytes(b"a.b.example.co.uk") is Some(db) {
  let dom_slice = db.view()
  let suf_slice = db.suffix().view()
  ignore((dom_slice, suf_slice))
}
```

## 接口说明

### 字符串与切片查询

- `domain(host)` / `domain_str(host)` / `domain_view(host)`：解析输入主机的可注册域名，依次返回 `Domain?`、`String?` 与 `StringView?`
- `suffix(host)` / `suffix_str(host)`：匹配输入主机的公共后缀部分，返回 `Suffix?` 与 `String?`
- `is_public_suffix(host)`：判断给定主机名本身是否为公共后缀
- `registrable(host)`：严格提取适合作为 `Set-Cookie` `Domain` 属性的可注册域名，拒绝 IP 字面量、`localhost` 及其子域与裸公共后缀
- `tld(domain)` / `host_port_tld(host)` / `url_host_port(url)` / `url_tld(url)`：从域名、带端口主机或完整 URL 中提取主域名，输入为 IP 或无效域名时原样保留

### 零拷贝字节查询与表对象

- `domain_bytes(host)` / `suffix_bytes(host)`：直接对 `BytesView` 执行查询，返回 `DomainBytes?` 与 `SuffixBytes?`
- `icann_table()`：返回内置静态 ICANN 公共后缀查找表 `PslTable`，提供 `domain`、`domain_bytes`、`suffix` 与 `suffix_bytes` 方法
- `Domain` / `Suffix`：分别提供 `to_string()`、`suffix()` 与 `is_icann()`、`is_fqdn()` 方法
- `DomainBytes` / `SuffixBytes`：分别提供 `view()`、`suffix()` 与 `is_icann()`、`is_fqdn()` 方法

源码与测试见 [psl](https://github.com/anydb-run/api/tree/main/psl)。
