# 原生服务

[启动入口](https://github.com/anydb-run/api/blob/main/demo/native/main.mbt) 读取进程环境变量，创建[共享路由](https://github.com/anydb-run/api/tree/main/demo/src)并启动 HTTP 服务。

在 `demo/` 下执行以下命令可指定端口。

```sh
PORT=18763 bun run dev
```

默认监听 `127.0.0.1:18762`。用 `HOST` 更改监听地址，用 `PORT` 更改端口。

## 编译部署

运行 `bun run build`，终端会打印可执行文件的绝对路径。部署时，在目标机器上设置环境变量并启动该文件。

服务从环境变量 `PG_URL` 和 `VK_URL` 读取连接串。设置 `READY_FILE` 后，服务就绪时将实际监听端口写入该文件，方便测试使用动态端口。
