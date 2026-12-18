# ihash

基于 AES 轮函数与多层 SIMD 树形折叠的高速哈希、XOF 与可跳转密钥流库，行为对齐 Rust [ihash](https://github.com/u220/ihash) 协议，各后端目标输出比特一致。

Native 目标采用 ARMv8 Crypto AES 与 x86_64 AVX-512 VAES / AES-NI（运行时分发，标量回退兼容无硬件指令处理器），Wasm 目标启用 SIMD128 VPERM AES，Wasm-GC 与 JS 目标运行零堆分配 T-Table AES，提供多宽度摘要、`Hasher` 增量哈希与支持 `seek` / `fork` 的 `Stream` 密钥流读取器。

## 使用示例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/ihash",
}
```

计算多种位宽摘要、增量写入以及派生确定性密钥流：

```moonbit
// 一次性计算 64 位与 256 位摘要
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// 增量流式写入多种标量与字节切片
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// 创建可随机定位（seek）与分支（fork）的密钥流
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## 接口说明

### 摘要计算

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`：接收零拷贝 `BytesView` 并可选指定 `seed`，计算不同宽度的小端摘要
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`：面向 `FixedArray[Byte]` 的零拷贝摘要接口

### 增量写入与流式密钥

- `Hasher`：`Hasher(seed?)`、`reset()`、`write_byte`、`write_uint16`、`write_uint32`、`write_uint64`、`write_uint128`、`update(view)`、`finalize`、`finalize_uint128`
- `Stream`：`Stream(data, seed?)`、`from_root(root)`、`root()`、`position()`、`seek(pos)`、`fork(label)`、`fill(dst, offset?, length?)`、`fill_uint64(dst, offset?, length?)`、`xor_in_place(buf, offset?, length?)`、`next_uint64()`

## 性能评测

${ ./bench.md }

评测源码与绘图脚本见 [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench)。
