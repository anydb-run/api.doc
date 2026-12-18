# rand

基于 [ihash](https://atomgit.com/anydb/api/tree/main/ihash) AES-CTR 密钥流驱动的确定性伪随机数生成库，具备块预读缓冲、Lemire 无偏区间采样、可跳转定位（`seek`）与树形分支（`fork`），并实现标准库 `@random.Source` 特征。

在 Native 目标借助 ARMv8 Crypto AES 与 x86_64 AVX-512 VAES / AES-NI 及 `@ihash.Stream::fill_uint64` 零拷贝批量生成，兼容 Wasm、Wasm-GC 与 JS 目标。

## 使用示例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/rand",
  "moonbitlang/core/random",
}
```

生成基础随机数、无偏区间、洗牌、分支子生成器并与标准库对接：

```moonbit
// 通过无符号种子初始化可复现的随机数生成器
let rng = @rand.Rng(seed=42UL)
let v = rng.uint64()
let r = rng.int32_range(-10, 10)
let p = rng.double()

// 无偏原地洗牌与随机抽样
let items = [1, 2, 3, 4, 5]
rng.shuffle(items)
let picked = rng.choose(items)

// 派生独立子生成器并按偏移随机跳转
let worker_rng = rng.fork(b"worker-0")
worker_rng.seek(256UL)
let raw = worker_rng.fill_bytes(64)

// 作为随机源传入标准库 @random.Rand
let std_rand = @random.Rand(generator=rng)
let n = std_rand.int(limit=100)
```

## 接口说明

- `Rng(seed?)` / `Rng::from_bytes(seed)` / `Rng::from_stream(stream)`：从整数种子、`BytesView` 字节序列或已有 `@ihash.Stream` 创建生成器
- `uint64()` / `uint32()` / `int64()` / `int32()` / `boolean()` / `float()` / `double()`：读取基础随机标量与 `[0.0, 1.0)` 均匀浮点
- `uint32_range(bound)` / `uint64_range(bound)` / `int32_range(lo, hi)`：基于 Lemire 宽乘法拒绝采样的无偏区间整数
- `fill_fixedarray(dst, offset?, length?)` / `fill_bytes(len)`：顺序写入或分配填充随机字节
- `shuffle(arr)` / `choose(arr)`：Fisher-Yates 原地洗牌与基于 `ArrayView` 的零拷贝随机选择
- `fork(label)` / `seek(pos)`：接收 `BytesView` 标签的独立子流派生与流偏移重定位
- `@random.Source` 实现：可直接交给 MoonBit 标准库 `@random.Rand` 调用

## 性能评测

${ ./bench.md }

评测源码与绘图脚本见 [rand/bench](https://atomgit.com/anydb/api/tree/main/rand/bench)。
