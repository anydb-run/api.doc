# bench

跨子包共享的性能微基准辅助库，提供自适应中位数计时器、确定性测试数据构建器与 JSON 指标格式化工具，支持 Native、Wasm、Wasm-GC 与 JS 目标。

## 使用示例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

使用自适应中位数计时器测量同步与异步内核耗时，并输出统一结构化指标：

```moonbit
// 准备确定性输入切片并执行自适应微基准计时
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// 按字节吞吐格式输出 JSON 指标
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## 接口说明

### 自适应中位数计时

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`：通过单次预热或时间预算校准迭代次数并返回 `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`：测量异步工作负载的每轮中位数微秒耗时

### 确定性数据与 JSON 指标

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`：生成跨基准测试可复现的伪随机字节序列
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`：构建标准基准结果 JSON 对象

源码与测试见 [bench](https://atomgit.com/anydb/api/tree/main/bench)。
