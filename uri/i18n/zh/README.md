# uri

纯 MoonBit 实现的通用 RFC 3986 连接串解析与百分号编解码库，依赖 [buf](https://atomgit.com/anydb/api/tree/main/buf)，同时支持 Native、Wasm-GC、Wasm 与 JS 目标。

支持主机端口解析、IPv6 方括号地址、逗号分隔多主机列表、只填密码的认证段、多字节 UTF-8 安全百分号解码，以及查询参数快捷读取。

## 使用示例

用 `Uri::parse_peers` 解析多节点连接串。可以在同一个地址中列出多个主机，也可以用逗号分隔完整地址。使用完整地址时，除主机和端口外的配置必须一致。

```moonbit
let db = @uri.Uri::parse_peers("postgres://u@db1,db2:5433/app")
let cache = @uri.Uri::parse_peers("valkey://cache1, valkey://cache2")
```

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/uri",
}
```

解析连接串与提取主机、查询参数：

```moonbit
// 解析含用户密码、多主机与查询参数的连接串
let u = @uri.Uri::parse(
  "postgres://alice:p%2Bw@db1.internal:5433,db2.internal/app?sslmode=require&connect_timeout=5",
)
let primary_host = u.host()
let primary_port = u.port(default=5432)
let sslmode = u.query_get("sslmode")
let timeout = u.query_int("connect_timeout")

// 单独解析主机端口（支持 IPv6 方括号与默认端口）
let hp = @uri.HostPort::parse("[::1]:6380", default_port=6379)
```

## 设计与优化

- `percent_decode` 在不含转义字符时直接切片返回，零额外字节分配
- 含有 `%XX` 转义时先按字节写入 `ByteBuf` 再统一按 UTF-8 解码，确保中文与多字节字符不乱码，并校验截断与非法 UTF-8 序列
- 查询串在 `query_get` 中将加号按空格解码，路径与认证密码中的加号保留原字符（常见于 Base64 密钥）

## 接口说明

### 主机与连接串类型

- `HostPort::parse(raw, default_port?)`：解析主机与端口字符串，校验端口区间并支持 IPv6
- `Uri::parse(raw)`：解析完整 URI，输出小写的 `scheme`、可选的 `username`/`password`、`hosts` 列表、`path`、`query` 键值列表与 `fragment`
- `Uri::host()` / `Uri::port(default~)`：获取首个主机及带默认回退的端口
- `Uri::query_get(key)` / `Uri::query_all(key)` / `Uri::query_int(key)` / `Uri::query_bool(key)`：读取单值、多值、整数与布尔查询参数

### 百分号编解码与错误

- `percent_decode(s, plus_as_space?)` / `percent_encode(s)`：UTF-8 安全的 RFC 3986 编解码
- `UriError`：包含 `InvalidUri`、`InvalidHostPort` 与 `InvalidPercentEncoding`，提供 `message()` 方法

源码与测试见 [uri](https://atomgit.com/anydb/api/tree/main/uri)。
