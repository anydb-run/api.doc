# 首页和查询接口

[路由入口](https://github.com/anydb-run/api/blob/main/demo/src/router.mbt)负责返回首页，并挂载 hix 生成的接口。原生服务和 Worker 都调用 `build_router()`。

- [页面](https://github.com/anydb-run/api/blob/main/demo/src/index.html)和[显示逻辑](https://github.com/anydb-run/api/blob/main/demo/src/index.js)负责展示查询结果。
- [查询函数](https://github.com/anydb-run/api/blob/main/demo/src/api/home/home.mbt)读取服务端配置，异步并发查询数据库。
- [生成目录](https://github.com/anydb-run/api/tree/main/demo/src/gen)保存函数编号、路由、编解码代码和打包后的网页。
