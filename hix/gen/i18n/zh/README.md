# hix/gen

`hix` RPC 代码生成器，从服务端 API 源码自动生成 MoonBit 路由分发代码与前端 JS/TS 调用桩。

扫描指定目录下的 MoonBit `pub async fn` 接口与 `#icode._` 数据类型，自动分配并持久化稳定的数字函数 ID（保留已删除函数占位符），同时产出 `icode` 编解码器、服务端 `RpcHandler` 适配器与前端类型声明。

服务端运行时见 [hix/core](https://github.com/anydb-run/api/tree/main/hix/core)，协议定义见 [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire)。

## 运行方式

该工具仅在 Native 目标构建运行，通过命令行参数指定扫描目录与输出路径：

```bash
moon run --target native hix/gen -- \
  --api demo/src/api \
  --gen demo/src/gen \
  --js _build/demo/client \
  --pkg-prefix anydb/api/demo/src/api
```

常用命令行参数说明：

- `--api <dir>`：待扫描的 API 分组根目录，默认为 `api`
- `--gen <dir>`：生成的 MoonBit 分发代码输出目录，默认为 `gen`
- `--js <dir>`：生成的 JS 与 `.d.ts` 客户端代码目录，默认为 `web/ui`
- `--pkg-prefix <mod/path>`：API 分组包的完整模块前缀（必填，例如 `anydb/api/demo/src/api`）
- `--write-pkg`：强制覆写 `<gen>/moon.pkg`（默认仅在该文件不存在时创建）
- `-h` / `--help`：打印命令行用法说明

## 扫描约定与产物

### 识别的参数角色

生成器根据 `pub async fn` 的参数类型自动注入运行时上下文或解码线上参数：

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`：注入请求上下文与响应头/Cookie 写入句柄（声明 `SetCookie` 或 `SetHeader` 时自动标记 `writes_head: true`）
- `@core.StreamTx[T]`：标记函数为流式端点（`is_stream: true`）并包装流式发送器
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`：按需注入异步提取器并生成前端对应鉴权或验证码绑定
- 其余常规参数：按线上入参处理并生成对应的 `icode` 解码器

### 生成文件说明

- `<api>/<group>/*.icode.mbt`：为 API 源码中标记 `#icode._` 的类型生成编解码器
- `<gen>/func.mbt`：持久化 `FUNC_<GROUP>_<FUNC>` 常量映射与 `// removed: ...` 历史占位注释
- `<gen>/<group>.mbt` 与 `<gen>/<group>.icode.mbt`：各分组的 `RpcHandler` 实现、服务构造器与多参解码器
- `<gen>/mount.mbt` 与 `<gen>/moon.pkg`：一键挂载所有 `PUT /<group>` 路由的 `mount` 函数及包依赖清单
- `<js>/<Group>.hix/api.js` 与 `api.d.ts`：按分组输出的前端 `icode` 编解码与调用接口
