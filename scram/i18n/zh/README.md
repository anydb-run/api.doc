# scram

纯 MoonBit 实现的 RFC 5802 / RFC 7677 SCRAM-SHA-256 认证状态机，依赖 [crypto](https://github.com/anydb-run/api/tree/main/crypto) 与 [lru](https://github.com/anydb-run/api/tree/main/lru)，同时支持 Native、Wasm-GC、Wasm 与 JS 目标。

以类型状态机在编译期约束握手调用顺序，并通过可选的盐析密钥缓存避免高频短连接重连时重复执行 PBKDF2 迭代计算。

## 使用示例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/scram",
}
```

使用类型状态机完成 SCRAM-SHA-256 双向认证：

```moonbit
// 可选：跨连接复用 PBKDF2 派生结果，降低重连 CPU 开销
let cache = @scram.SaltedCache(capacity=32)

// 初始化握手，生成客户端首条消息并进入 WaitServerFirst 状态
let (st1, client_first) = @scram.start("pencil", username="user")

// 校验服务端首条消息、派生密钥并生成客户端终条消息
let (st2, client_final) = st1.step(server_first, cache=cache)

// 常量时间校验服务端签名
let verified = st2.verify(server_final)
let _ = (client_first, client_final, verified)
```

## 安全与优化

- 类型状态机 `WaitServerFirst -> WaitServerFinal` 在编译期约束 `step` 与 `verify` 调用顺序
- `sasl_escape` 按标准对用户名中的等号与逗号转义，无特殊字符时不产生额外分配
- 校验服务端随机串前缀扩展长度与最大迭代次数上限，防止服务端诱导过量计算或降级
- 构造待签名报文时仅执行一次 UTF-8 编码，并使用常量时间字节比较核对服务端签名

## 接口说明

### 状态机与缓存

- `start(password, username?, nonce?)`：初始化握手并返回 `(WaitServerFirst, client_first_message)`
- `WaitServerFirst::step(server_first, max_iterations?, cache?)`：解析服务端盐值与迭代数并返回 `(WaitServerFinal, client_final_message)`
- `WaitServerFinal::verify(server_final)`：核对服务端 `v=` 签名，识别 `e=` 错误字段
- `SaltedCache(capacity?)` / `length()` / `clear()`：构建与管理受容量限制的 PBKDF2 盐析缓存
- `sasl_escape(username)`：按 SASLprep 规则转义用户名中的特殊字符

### 错误类型

- `ScramError`：包含 `InvalidMessage`、`InvalidNonce`、`InvalidIterations`、`InvalidBase64` 与 `ServerError`，提供 `message()` 方法

源码与测试见 [scram](https://github.com/anydb-run/api/tree/main/scram)。
