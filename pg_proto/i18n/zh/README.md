# pg_proto

纯 MoonBit 实现的 PostgreSQL Wire v3 无 I/O 协议编解码器与状态机，独立于传输层与异步运行时，同时支持 Native 与 Wasm-GC 目标。

覆盖 Startup、SSLRequest、SCRAM-SHA-256 / MD5 / 明文认证、Simple Query 与 Extended Query 单缓冲报文构造、基于 `@buf.ReadBuf` 的流式帧解码、类型编解码以及事务控制语句守卫。

## 使用示例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/pg_proto",
}
```

构造预编译执行组合报文，并解码流式响应帧：

```moonbit
// 缓存未命中时在单次往返内合并 Parse、Bind、Describe、Execute 与 Sync
let wire = @pg_proto.encode_prepare_and_execute(
  "stmt_1",
  "SELECT id, name FROM users WHERE id = $1",
  [@pg_proto.ToParam::to_param(42L)],
)

// 将读入字节喂入增量解码器并按帧处理
let dec = @pg_proto.Decoder()
let frames = dec.feed(server_bytes)
let _ = (wire, frames)
```

## 设计与性能

- 共享滑动读缓冲：复用 `@buf.ReadBuf` 在线性时间内拆解跨网络包的 `tag + length + payload` 报文帧，避免结果集流式到达时的重复字节搬移
- 单缓冲原位构造：前端编码器共享 `@buf.ByteBuf` 并在编码结束后通过 `@buf.ByteBuf::patch_uint32_be` 原位回填报文长度，无需分片拼接
- 单往返预编译合并：`encode_prepare_and_execute` 与 `write_prepare_and_execute_into` 将 `Parse`、`Bind`、`Describe`、`Execute` 与 `Sync` 写入同一缓冲，可前置 `write_close_stmt_into` 清理淘汰语句
- 控制指令守卫：`is_tx_control_sql` 跳过字符串字面量与注释中的关键字，并识别 `BEGIN ATOMIC ... END` 函数体，拦截在共享管道或连接池中直接发送裸 `BEGIN`、`COMMIT`、`ROLLBACK`

## 接口说明

### 报文编解码与流式帧解析

- `Frame` 与 `Decoder`：`Decoder()`、`push(chunk)`、`next_frame()`、`next_frame_with(f)`、`peek_tag()`、`pending_length()`、`feed(chunk)`
- `encode_frame(tag, payload)`、`startup(database, user, extra?)`、`SSL_REQUEST_BYTES`、`cancel_request(pid, secret)`、`terminate_frame`
- `write_simple_query_into(buf, sql)`、`write_extended_unnamed_into(buf, sql, params)`、`write_prepare_and_execute_into(buf, name, sql, params)`、`write_execute_prepared_into(buf, name, params, result_formats?)`、`write_close_stmt_into(buf, name)`、`write_sync_into(buf)`、`encode_prepare_and_execute(name, sql, params)`
- `MAX_PARAMS` 与 `check_param_count(params)`：参数个数按无符号 `UInt16` 编码，超限时抛出 `ProtoError("too many parameters")`
- `copy_data(chunk)`、`write_copy_data_into(buf, chunk)`、`copy_done()`、`copy_fail(msg)`、`parse_copy_response(payload)`
- 后端帧解析：`parse_auth`、`parse_row_description`、`Column::with_format`、`parse_data_row(payload, columns, type_map?)`、`parse_command_complete`、`affected_rows_from_tag`、`parse_error`、`parse_notification`、`parse_parameter_status`、`parse_backend_key`、`parse_ready_for_query`

### 认证、数据类型与错误

- `parse_auth(payload)`、`password_message(password)`、`md5_password_message(password, user, salt)`、`ScramClient`（`start(password, nonce?)`、`reply(server_first, cache?)`、`verify(server_final)`）
- `Value`、`Param`、`ToParam`、`FromSql`、`supports_binary_result(type_oid)`、`decode_value(bytes, oid, format?, type_map?)`：支持整型、浮点（含二进制 `OID_FLOAT4` / `OID_FLOAT8`）、布尔、文本、字节串、`OID_UUID` 二进制解码、JSONB、一维数组与按列 OID 协商二进制结果格式；`Text` 标量参数以 OID 0 发送，由服务端按上下文推断类型
- `is_tx_control_sql(sql)`：检测裸 SQL 事务控制语句，保护事务状态一致性
- `ProtoError`、`DecodeError`、`ServerError`：协议错误、类型解码错误与服务端错误结构体，其中 `ProtoError` 与 `DecodeError` 提供 `message()` 方法

依赖 [buf](https://github.com/anydb-run/api/tree/main/buf) 与 [scram](https://github.com/anydb-run/api/tree/main/scram)，源码与单元测试见 [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto)。
