# captcha

流光粒子点选验证码生成与校验库，同时支持 Native、Wasm、Wasm-GC 与 JS 目标。

挑战图像渲染为动态 WebP 动画，内部依赖 [webp](https://github.com/anydb-run/api/tree/main/webp) 完成有损动画编码，并通过 [blake3](https://github.com/anydb-run/api/tree/main/blake3) 确定性密钥派生与 WyRand 伪随机流保证无状态命中区域与 Rust 实现逐坐标一致。

## 使用示例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/captcha",
}
```

生成验证码、渲染交互提示并异步持久化与校验用户点击：

```moonbit
// 无 I/O 纯函数方式（适合宿主自行控制异步存储的场景）
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// 宿主异步写入存储并在校验时原子删除 seed，再核对点击坐标
@captcha.verify_clicks(cfg, salt, seed, clicks)

// 异步 Store 方式（支持协程挂起接入后端存储）
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// 生成挑战并异步写入 store（带 ttl_s~ 秒级过期时间）
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips 为有序 SVG 提示图形，ch.rounds[0].webp 为动态 WebP 字节流

// 校验时触发原子 del(seed) 消费，验证后吊销种子
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

使用独立函数推导命中区或生成单轮挑战：

```moonbit
// 只推导校验点位，不执行图像渲染
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// 独立渲染指定轮次的交互图形与动态 WebP
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## 接口说明

### 异步存储契约

- `Store`：协程异步一次性挑战状态存储特征，包含 `async fn put(Self, Bytes, ttl_s~ : Int32)`（写入种子及秒级过期时间）与 `async fn del(Self, Bytes) -> Bool`（原子删除并返回种子是否有效）
- `MemStore(max_entries?, now_ms?)`：内存映射 `Store` 参考实现，支持最大条目上限与自定义时钟回调

### 生成与校验入口

- `Config` / `Config::default()`：配置画布宽高、编码质量、过期时间、轮数与命中容差
- `create_challenge(cfg, salt, seed)`：无 I/O 纯函数，生成包含所有轮次的 `Challenge`
- `verify_clicks(cfg, salt, seed, clicks)`：无 I/O 纯函数，零额外分配校验点击坐标与圆域命中状态
- `Captcha(store, salt, config?)`：绑定部署盐值 `salt`、可选配置 `Config` 与存储后端并校验参数
- `Captcha::create_with_seed(seed)`：异步生成 `Challenge` 并通过 `put(seed, ttl_s~)` 写入 `store`
- `Captcha::verify(seed, clicks)`：触发原子 `del(seed)` 消费调用并校验点击坐标
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`：按确定性布局算法返回所有 `Target`（圆心与命中半径）并判定坐标是否命中
- `generate_round(cfg, salt, seed, round_idx)`：独立渲染单轮 `Round` 图像与 SVG 提示

### 常量与错误

- `SALT_LEN`、`SEED_LEN`、`DEFAULT_TTL_S`、`DEFAULT_MAX_SEEDS`、`MAX_ROUND`：盐值、种子、默认有效期、默认最大缓存种子数与最大轮数约束
- `CaptchaError`：`InvalidConfig`、`InvalidRound`、`InvalidLength`、`VerifyFail`、`Expired`、`WebpEncode`、`StoreError(String)`，提供 `message()` 方法

## 架构设计

- 确定性密码学派生：使用 [blake3](https://github.com/anydb-run/api/tree/main/blake3) 的 `hash_uint64_block` 在标量寄存器内零分配派生种子，结合 `WyRand` 保证跨后端命中坐标一致
- 天光背景与粒子批处理：粒子分布采用结构体数组预计算正余弦相位分量，Native 后端通过 C/SIMD 扩展加速 ARM64 NEON 与 x86_64 AVX2 天光绘制与无分支光斑混叠，其余后端运行标量或 SWAR 路径并按包络盒剔除不可见范围

## 性能评测

${ ./bench.md }

基准程序与耗时剖析配置见 [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench)。
