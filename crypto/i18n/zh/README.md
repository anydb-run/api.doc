# crypto

纯 MoonBit 实现的加密原语与随机字节扩展库，同时支持 Native 与 Wasm-GC 目标，无需依赖运行时内置密码学绑定。

覆盖 SHA-256、SHA-1、HMAC-SHA256、PBKDF2-HMAC-SHA256、MD5 与恒定时间比较，满足 PostgreSQL SCRAM-SHA-256 / MD5 认证以及摘要编码需求；随机字节在 Native 端通过平台密码学接口读取系统熵源，在 Cloudflare Workers 等 Wasm-GC 宿主机环境可通过钩子注入宿主随机源。

## 使用示例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/crypto",
}
```

计算消息摘要、密钥派生并进行恒定时间校验：

```moonbit
// 计算 SHA-256 与 HMAC-SHA256 摘要
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// 按 SCRAM-SHA-256 规则执行 PBKDF2 密钥派生
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// 使用恒定时间比较避免时序侧信道
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

在无操作系统随机设备的环境中（如 Cloudflare Workers），启动时注册宿主随机源：

```moonbit
// 注入宿主提供的加密级随机字节生成器
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## 接口说明

### 摘要与认证算法

- `sha256(data)` / `sha256_hex(data)`：计算 SHA-256 原始字节或十六进制字符串
- `sha1(data)` / `sha1_hex(data)`：计算 SHA-1 原始字节或十六进制字符串（如脚本摘要校验与握手计算）
- `hmac_sha256(key, msg)`：计算 HMAC-SHA256 消息认证码
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`：计算 PBKDF2-HMAC-SHA256 派生密钥
- `md5(data)` / `md5_hex(data)`：计算 MD5 摘要，供 PostgreSQL 传统 MD5 认证使用
- `constant_time_eq(a, b)`：定长字节切片恒定时间比对

### 编码与安全随机

- `hex_encode(data)` / `hex_decode(str)`：小写十六进制编码与严格偶数长度 ASCII 十六进制解码，格式非法时抛出 `CryptoError`
- `base64_encode(data)` / `base64_decode(str)`：标准 Base64 编解码，格式错误时抛出 `CryptoError`
- `base64url_encode(data)` / `base64url_decode(str)`：无填充 URL 安全 Base64（RFC 4648）编解码，校验尾比特并在非法输入时抛出 `CryptoError`
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`：获取安全随机字节、注册自定义随机源钩子以及检测当前环境是否具备可用的 CSPRNG

源码与单元测试见 [crypto](https://github.com/anydb-run/api/tree/main/crypto)。
