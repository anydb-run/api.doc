# buf

零拷贝可扩展字节缓冲、滑动流式读缓冲与大小端整数读写库，同时支持 Native、Wasm-GC、Wasm 与 JS 目标。

以 `FixedArray[Byte]` 作为底层连续存储，写侧 `ByteBuf` 提供内联整数写入与原位回填，读侧 `ReadBuf` 提供均摊线性时间的滑动窗口与零拷贝整型、ASCII、UTF-8 及行定界符检索，并在空闲回落时缩容归还内存。

## 使用示例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/buf",
}
```

使用 `ByteBuf` 组装二进制消息并回填长度，使用 `ReadBuf` 流式解析数据包：

```moonbit
// 按容量提示创建写缓冲，顺序写入标识、占位长度与负载
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// 使用滑动读缓冲增量读取字段与行定界符
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## 接口说明

### 写缓冲

- `ByteBuf(capacity?)`：按可选初始容量创建写缓冲
- `length()` / `capacity()` / `is_empty()` / `raw_data()`：查询已写字节数、底层容量与 `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`：复用缓冲、调整长度或在空闲时缩容
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`：追加单字节、定长数组片段、`BytesView`、UTF-8 文本与零分配十进制整数
- `utf8_byte_length(text)`：零分配计算与 `write_string_utf8` 字节一致的 UTF-8 长度
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`：小端整型追加与原位回填
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`：大端整型追加与原位回填
- `view()` / `to_bytes()`：返回已写入区间的零拷贝 `BytesView` 或导出不可变 `Bytes`

### 滑动读缓冲

- `ReadBuf(warm_capacity?, max_idle_capacity?)`：创建带常驻容量与空闲回收上限的流式读缓冲
- `push(chunk)` / `consume(n)` / `clear()`：追加分片、前移消费窗口，并在超限后消费归零时缩容回常驻容量
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`：查询未读窗口、支持下标读取、零拷贝视图切片与字节提取
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`：无拷贝大端与小端整数读取
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`：基于 SWAR 的零分配有符号十进制 ASCII 整数解析与溢出校验
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`：零拷贝 ASCII 检验、大小写忽略比对与字符串解码
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`：查找单字节、CRLF 与空行分隔位置

### 固定缓冲与文本字节转换工具

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`：读取 `BytesView` 指定偏移处的整数
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`：面向 `FixedArray[Byte]` 的小端直接读写
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`：Latin-1 字节与单字节 JS 字符串双向转换

## 性能评测

${ ./bench.md }

评测源码与绘图脚本见 [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench)。
