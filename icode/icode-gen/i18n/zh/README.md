# icode-gen

`anydb/icode` 的静态代码生成命令行工具，基于 `moonbitlang/parser` 官方语法解析 `#icode.*` 外部属性并生成零反射编解码代码。

## 安装

```bash
moon install anydb/icode/icode-gen
```

默认安装到 `~/.moon/bin/icode-gen`。

## 命令行用法

在项目根目录或指定目录执行：

```bash
# 扫描当前目录并生成或更新 *.icode.mbt
icode-gen

# 只扫描指定包或文件
icode-gen src/model.mbt lib/

# 检查生成文件是否最新（适合 CI，过期返回非零退出码）
icode-gen --check
```

## 配置与注解

在使用 `#icode.*` 的包目录下配置 `moon.pkg`（两段式外部工具属性天然零警告，无需屏蔽任何编译器告警）：

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` 会自动读取包目录的 `moon.pkg` 中 `@别名`（默认 `@icode`；若直接导入 `"anydb/icode/lib"` 无别名则使用 `@lib`）。

支持的类型与字段注解：

- `#icode._`：同时生成编码器与解码器
- `#icode.encode` / `#icode.decode`：仅生成编码或仅生成解码逻辑（可单独或组合标注）
- `#icode.default`（标在结构体或尾部字段）：允许解码旧数据时按 `Default::default()` 填充缺失的尾部字段
- `#icode.default(expr)`（标在字段）：缺失字段使用自定义默认表达式初始化
- `#icode.skip`：跳过该字段的序列化与反序列化

## 目录扫描规则

`icode-gen` 仅处理普通 `.mbt` 源码，跳过 `*.icode.mbt`、`*_test.mbt` 和 `*_wbtest.mbt`。扫描时自动跳过以下构建、依赖与隐藏目录，且不跟随符号链接以免遇到悬空链接报错：

- 所有以 `.` 开头的目录（如 `.git`、`.mooncakes`、`.repos`、`.agents`）
- `_build`、`target`、`node_modules`、`doc`、`_tmpl` 以及 `*.dSYM` 调试符号目录
