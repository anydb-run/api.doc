# singleflight

基于 [rt](https://github.com/anydb-run/api/tree/main/rt) 构建的并发去重执行原语库，同时支持 Native 与 Wasm-GC 目标。

当多个异步协程并发请求同一操作（如建连、拓扑刷新、语句预编译或缓存回源）时，仅由首个发起方执行一次并将结果或错误广播给其余等待方。

## 使用示例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/rt",
  "anydb/api/singleflight",
}
```

对同一键的并发调用自动合并为单次执行：

```moonbit
// 按键去重执行器，完成后自动清理内部键表
let group : @singleflight.Group[String, String] = @singleflight.Group()
let results = @rt.all([
  () => group.run("user:1", () => "loaded"),
  () => group.run("user:1", () => "duplicate"),
])

// 单槽去重器无需键值映射，适合重连或全局刷新
let flight : @singleflight.Flight[Int] = @singleflight.Flight()
let value = flight.run(() => 42)
```

## 取消语义与特性

- 单个跟随等待方被取消时仅解除自身等待，不影响执行中的主协程与其他等待方
- 主协程被取消时向所有等待方抛出 `FlightCancelled` 错误并清理挂起状态
- 提供 `forget()` 分离当前进行中的调用，使后续请求开启新执行而不影响既有等待方
- `Group[K, V]` 在执行完成或异常退出时按实例标识清理键项，避免误删 `forget` 后新建的条目

## 接口说明

### 单槽去重

- `Flight()`：创建单槽去重器
- `run(f)`：并发合并执行异步闭包 `f`
- `is_active()` / `forget()`：查询是否有主协程执行中，或分离当前在途状态

### 按键分组去重

- `Group()`：创建按键去重分组
- `run(key, f)`：按 `key` 合并并发异步调用
- `is_active(key)` / `forget(key)` / `length()` / `clear()`：查询键状态、分离单键或重置分组

### 错误类型

- `FlightError::FlightCancelled`：主执行协程被取消时向跟随等待方抛出的错误，提供 `message()` 方法

源码与测试见 [singleflight](https://github.com/anydb-run/api/tree/main/singleflight)。
