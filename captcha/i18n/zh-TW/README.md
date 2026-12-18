# captcha

流光粒子點選驗證碼產生與校驗庫，同時支援 Native、Wasm、Wasm-GC 與 JS 目標。

挑戰圖像渲染為動態 WebP 動畫，內部依賴 [webp](https://github.com/anydb-run/api/tree/main/webp) 完成有損動畫編碼，並透過 [blake3](https://github.com/anydb-run/api/tree/main/blake3) 確定性金鑰衍生與 WyRand 偽隨機流保證無狀態命中區域與 Rust 實現逐座標一致。

## 使用範例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/captcha",
}
```

產生驗證碼、渲染互動提示並異步持久化與校驗使用者點擊：

```moonbit
// 無 I/O 純函數方式（適合宿主自行控制異步儲存的場景）
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// 宿主異步寫入儲存並在校驗時原子刪除 seed，再核對點擊座標
@captcha.verify_clicks(cfg, salt, seed, clicks)

// 異步 Store 方式（支援協程掛起接入後端儲存）
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// 產生挑戰並異步寫入 store（帶 ttl_s~ 秒級過期時間）
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips 為有序 SVG 提示圖形，ch.rounds[0].webp 為動態 WebP 位元組流

// 校驗時觸發原子 del(seed) 消費，驗證後吊銷種子
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

使用獨立函數推導命中區或產生單輪挑戰：

```moonbit
// 只推導校驗點位，不執行圖像渲染
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// 獨立渲染指定輪次的互動圖形與動態 WebP
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## 介面說明

### 異步儲存契約

- `Store`：協程異步一次性挑戰狀態儲存特徵，包含 `async fn put(Self, Bytes, ttl_s~ : Int32)`（寫入種子及秒級過期時間）與 `async fn del(Self, Bytes) -> Bool`（原子刪除並返回種子是否有效）
- `MemStore(max_entries?, now_ms?)`：記憶體映射 `Store` 參考實現，支援最大條目上限與自訂時鐘回調

### 產生與校驗入口

- `Config` / `Config::default()`：設定畫布寬高、編碼品質、過期時間、輪數與命中容差
- `create_challenge(cfg, salt, seed)`：無 I/O 純函數，產生包含所有輪次的 `Challenge`
- `verify_clicks(cfg, salt, seed, clicks)`：無 I/O 純函數，零額外分配校驗點擊座標與圓域命中狀態
- `Captcha(store, salt, config?)`：綁定部署鹽值 `salt`、可選設定 `Config` 與儲存後端並校驗參數
- `Captcha::create_with_seed(seed)`：異步產生 `Challenge` 並透過 `put(seed, ttl_s~)` 寫入 `store`
- `Captcha::verify(seed, clicks)`：觸發原子 `del(seed)` 消費呼叫並校驗點擊座標
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`：按確定性佈局演算法返回所有 `Target`（圓心與命中半徑）並判定座標是否命中
- `generate_round(cfg, salt, seed, round_idx)`：獨立渲染單輪 `Round` 圖像與 SVG 提示

### 常量與錯誤

- `SALT_LEN`、`SEED_LEN`、`DEFAULT_TTL_S`、`DEFAULT_MAX_SEEDS`、`MAX_ROUND`：鹽值、種子、預設有效期、預設最大快取種子數與最大輪數約束
- `CaptchaError`：`InvalidConfig`、`InvalidRound`、`InvalidLength`、`VerifyFail`、`Expired`、`WebpEncode`、`StoreError(String)`，提供 `message()` 方法

## 架構設計

- 確定性密碼學衍生：使用 [blake3](https://github.com/anydb-run/api/tree/main/blake3) 的 `hash_uint64_block` 在標量寄存器內零分配衍生種子，結合 `WyRand` 保證跨後端命中座標一致
- 天光背景與粒子批次處理：粒子分佈採用結構體陣列預計算正餘弦相位分量，Native 後端透過 C/SIMD 擴充加速 ARM64 NEON 與 x86_64 AVX2 天光繪製與無分支光斑混疊，其餘後端執行標量或 SWAR 路徑並依包絡盒剔除不可見範圍

## 效能評測

${ ./bench.md }

基準程式與耗時剖析配置見 [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench)。
