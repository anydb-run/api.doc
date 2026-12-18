# demo/app/gen

[hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) によりサンプルアプリ用に自動生成された RPC ルーティング配信・パラメータ入出力のグルーパッケージです。手動編集しないでください。

[demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) と [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) 内のすべての公開非同期関数をまとめ、安定した数値の関数 ID 定数、サーバーサイドのエンドポイントアダプター、およびワンクリックで関数をマウントする機能を提供します。

## 再生成

`demo/app/api` 配下のインターフェース定義を変更した後、コード生成器を実行して本パッケージおよびフロントエンドの宣言を更新してください：

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## エクスポートインターフェース

- `mount(router, cfg?)`：`PUT /todo` と `PUT /probe` のルーティングを `@srv.Router` にマウントし、ルーターを返します
- `todo_service(cfg?)` / `probe_service(cfg?)`：それぞれ対応するグループの `@core.RpcService` インスタンスを構築します
- `TodoHandler` / `ProbeHandler`：`@core.RpcHandler` を実装する静的ディスパッチャー型
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`：各リモートプロシージャに対応する `UInt32` 型の関数 ID 定数
