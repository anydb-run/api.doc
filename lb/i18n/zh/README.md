# lb

纯 MoonBit 实现的负载均衡与指数退避算法库，零外部依赖，同时支持 Native、Wasm-GC、Wasm 与 JS 目标。

抽离平滑加权轮询、等概率与加权随机洗牌以及带抖动的截断指数退避算法，不绑定系统时钟或随机源，便于确定性单测与跨平台复用。

## 使用示例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/lb",
}
```

配置指数退避与平滑加权轮询调度器：

```moonbit
// 计算第 attempt 次重连延迟，受上限封顶并应用抖动策略
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// 按权重创建平滑加权轮询调度器
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// 原地计算候选节点切片的故障转移顺序
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## 算法与特性

- `Swrr` 在全部节点权重相等时走常数时间游标轮询快路径；非等权时保持平滑分布，避免高权重节点连续突发
- `Swrr::order_subset`、`uniform_shuffle` 与 `weighted_shuffle` 均支持基于下标区间原地重排，零额外切片分配
- `Backoff::delay_ms` 使用位运算截断上限与 `Int64` 算术防止位移溢出，支持 `None`、`Full` 与 `Equal` 抖动

## 接口说明

### 截断指数退避

- `Jitter`：抖动模式枚举（`None`、`Full`、`Equal`）
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`：构造配置并计算退避毫秒数

### 平滑加权轮询与洗牌

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`：构造与重置调度状态
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`：选出下一节点或为候选切片排定优先级序列
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`：无放回等权与加权洗牌

### 错误类型

- `LbError`：包含 `InvalidBackoff` 与 `InvalidWeights`，提供 `message()` 方法

源码与测试见 [lb](https://github.com/anydb-run/api/tree/main/lb)。
