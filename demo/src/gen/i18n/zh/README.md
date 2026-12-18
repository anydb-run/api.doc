# 生成首页和接口

在 `demo/` 下运行 `./gen.js` 更新生成文件。修改接口时编辑[查询函数](https://github.com/anydb-run/api/blob/main/demo/src/api/home/home.mbt)，修改网页时编辑[页面源码](https://github.com/anydb-run/api/tree/main/demo/src)。

[hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) 从 `func.mbt` 读取已有编号，生成路由和参数解码器。返回类型的编解码器与类型定义放在同一个包中。

浏览器客户端和类型声明写入 `_build/demo/client/Home.hix/`。Bun 把客户端和网页合并到 `page.mbt`，部署时无需额外复制静态文件。
