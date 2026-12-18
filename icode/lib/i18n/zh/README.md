# icode/lib

MoonBit 列式二进制序列化与反序列化核心库，面向 Native（LLVM）与 Wasm-GC 双目标。

同类字段按列重组压缩，兼顾小体积与高吞吐，并与 Rust 版 `icode` 保持小端序线协议一致。

## 性能评测

${ ./bench.md }

## 安装与使用示例

安装依赖与代码生成工具：

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

在 `moon.pkg` 中导入运行时（`#icode.*` 属于 MoonBit 外部工具属性命名空间，零编译器警告）：

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

在结构体或枚举上添加 `#icode._` 标记，运行 `icode-gen` 生成 `*.icode.mbt` 编解码代码后直接调用：

```moonbit
// 直接编码与解码
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// 复用输出缓冲区减少内存分配
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// 自定义解码长度上限（防恶意畸形输入）
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## 核心接口

- `encode`：将实现了 `Encode` 的值序列化为确定性小端序字节流
- `encode_with_out`：复用 `Out` 缓冲区进行序列化
- `decode`：使用默认上限解码实现了 `Decode` 的值，失败抛出 `IcodeError`
- `decode_with_limit`：使用自定义列长度上限解码
- `Out::new` / `Out::clear`：创建与重置可复用编码缓冲区
- `IcodeError`：解码错误枚举（含越界、编码畸形、UTF-8 校验失败、重键等）
