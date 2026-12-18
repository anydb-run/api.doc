# anydb/icode

面向 Native（LLVM）与 Wasm-GC 双目标的 MoonBit 列式二进制序列化与反序列化库，与 Rust 版 `icode` 及 JS 版 `@i18n.site/icode` 保持小端序线协议逐字节互通。

同类字段按列重组，结合位压缩、PFOR 异常修补、字符串分段字典与 v128 SIMD / 标量通道，兼顾高吞吐与低编码体积。

## 安装与配置

在项目中添加运行时依赖并安装代码生成命令行工具：

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

在需要编解码的包目录中配置 `moon.pkg`（采用 MoonBit 外部工具属性命名空间 `#icode.*`，编译器零警告，无需关闭任何告警）：

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## 快速开始

在结构体或枚举上标注 `#icode._`（或单独标注 `#icode.encode` / `#icode.decode`）：

```moonbit
#icode._
pub enum Kind {
  Sensor
  Gateway
}

#icode._
pub struct Metric {
  id : UInt
  kind : Kind
  label : String
  value : Float
}
```

运行 `icode-gen` 生成同目录的 `*.icode.mbt` 编解码代码（CI 校验模式使用 `icode-gen --check`）：

```bash
icode-gen
icode-gen --check
```

在业务代码中直接序列化或反序列化：

```moonbit
// 直接编码与解码
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// 复用输出缓冲区减少内存分配
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// 自定义解码长度上限（防恶意畸形输入）
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## 模块组成

- `anydb/icode/lib`：核心列式二进制运行时（`Encode`、`Decode`、`Out`、`IcodeError`、SIMD 与标量压缩解码器）
- `anydb/icode/ast`：基于 `moonbitlang/parser` 的 `#icode.*` 语法解析与代码生成器库
- `anydb/icode/icode-gen`：独立可执行代码生成工具 `icode-gen`，扫描源码并生成 `*.icode.mbt`

## 性能评测

基于 `log`、`mesh`、`minecraft_savedata`、`mk48` 四组基准，在 Native（Apple M2 Max）与 Wasm-GC（moonrun release）下对比官方 `moonbitlang/protobuf` 与 `@json`：

- 相对 `moonbitlang/protobuf`：双目标序列化几何平均吞吐提升 16.5x（Native 31.0x、Wasm-GC 8.8x），反序列化提升 10.8x（Native 8.9x、Wasm-GC 13.0x），原始体积减小 57.5%
- 相对 `core/json`：双目标序列化几何平均吞吐提升 23.6x（Native 33.1x、Wasm-GC 16.8x），反序列化提升 28.8x（Native 26.7x、Wasm-GC 31.1x），原始体积减小 87.6%

![MoonBit 序列化与反序列化吞吐对比（Native 与 Wasm-GC）](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit 编码体积对比（icode、moonbitlang/protobuf、JSON）](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
