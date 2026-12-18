# vk_proto

纯 MoonBit 实现的 Valkey / Redis RESP3 与 RESP2 兼容协议编解码器，涵盖无 I/O 流式解析器、零拷贝快捷路径、只读判定矩阵、控制命令守卫以及 Cluster CRC16 哈希槽计算。

独立于套接字与异步框架，同时适配 Native、Wasm-GC 与 Cloudflare Workers 目标。

## 使用示例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/vk_proto",
}
```

编码单条或管道命令、计算集群哈希槽并检查只读安全性：

```moonbit
// 批量编码多条请求至同一个 ByteBuf
let buf = @buf.ByteBuf()
@vk_proto.encode_pipeline_into(buf, [
  [Text("HELLO"), Text("3")],
  [Text("GET"), Text("user:{42}:name")],
])

// 按 Cluster {hash_tag} 规则计算哈希槽（0..SLOT_COUNT）
let slot = @vk_proto.key_slot("user:{42}:name")

// 校验只读安全与非事务控制性（命令名只需大写一次）
let args : Array[@vk_proto.Arg] = [Text("GET"), Text("k")]
let name = @vk_proto.cmd_name(args)
let can_retry = @vk_proto.is_readonly_named(name, args)
let is_ctrl = @vk_proto.is_control_cmd([Text("MULTI")])
let _ = (slot, can_retry, is_ctrl)
```

## 设计与性能

- 零拷贝双路径编解码：编码侧写入 `@buf.ByteBuf` 并借助 `@buf.utf8_byte_length` 与 `@buf.ByteBuf::write_ascii_int64` 消除临时字符串与 UTF-8 缓冲分配；解码侧 `Decoder` 基于 `@buf.ReadBuf` 构建，首包直解析、分包复用 `@buf.ReadBuf::find_crlf_in` 与 `@buf.parse_ascii_int64`，支持 RESP3 `Push`、`Map`、`Set`、`Big`、`Verbatim` 与 RESP2 类型
- 查表式 CRC16-XMODEM：内置定长查找表实现集群哈希槽计算，遵守首个非空 `{tag}` 分片约定
- 命令属性矩阵：基于内置只读集合与子命令派发（含 `ACL`、`CLIENT`、`CLUSTER`、`COMMAND`、`CONFIG`、`FUNCTION`、`OBJECT`、`PUBSUB`、`SCRIPT`、`SENTINEL` 等），避免对写命令与不确定命令误重试
- 会话与事务状态守卫：`is_control_cmd` / `is_pipeline_control_cmd` 拦截在连接池通道中直接发送裸 `MULTI`、`EXEC`、`ASKING`、`READONLY`、`SELECT`、`SUBSCRIBE` 等状态变更指令；`is_pubsub_or_tx_cmd` 识别在独占连接上也会破坏请求与响应顺序的订阅及事务指令
- 浮点参数编码：正负无穷写作 `inf` / `-inf`，`NaN` 写作 `nan`

## 接口说明

### 编解码与类型转换

- `Arg`（`Text`、`Bytes`、`Int`、`Double`、`Bool`）、`ToArg`、`Resp`、`FromResp`：支持字符串（`String`、`StringView`）、二进制字节（`Bytes`、`BytesView`）、整数、浮点数、布尔及 `Map[K, V]` 双向编解码
- `Resp` 辅助方法：`is_null()`、`is_error()`、`error_message()`、`as_text()`、`as_bytes()`、`as_int()`、`as_double()`、`as_bool()`
- `encode_command_into(@buf.ByteBuf, args)` / `encode_pipeline_into(@buf.ByteBuf, cmds)`
- `Decoder`：`Decoder()`、`feed(chunk)`、`clear()`
- `RespError`：解码与转换错误，提供 `message()` 方法

### 路由分槽与安全属性检查

- `SLOT_COUNT`、`key_slot(str)`、`key_slot_bytes(bytes)`、`key_slot_arg(arg)`（非字符串键按线上文本形式计算）
- `arg_text_upper(arg)` / `cmd_name(args)`：提取并大写单个参数或命令名，供 `*_named` 变体复用
- `is_readonly(args)`、`is_readonly_named(name, args)`、`is_pipeline_readonly(cmds)`
- `is_control_cmd(args)`、`is_control_named(name, args)`、`is_pipeline_control_cmd(cmds)`、`is_pubsub_or_tx_cmd(args)`
- `hello_args(username?, password?, client_name?)`、`auth_args(username?, password~)`、`select_args(database)`

依赖 [buf](https://github.com/anydb-run/api/tree/main/buf)，源码与单元测试见 [vk_proto](https://github.com/anydb-run/api/tree/main/vk_proto)。
