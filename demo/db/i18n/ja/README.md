# demo/db

`native`・`wasm`・`wasm-gc` ターゲット間でデータベースとキャッシュの検出を適応させるライブラリ。コマンドラインのローカルサービスとエッジ関数のエントリポイント間で重複する接続コードを排除することを目的とする。

PostgreSQL と Valkey のピア接続および検出の実装を [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe) に登録し、コア業務パッケージがデータベースクライアントへの依存を一切持たない状態を維持する。

## 使用方法とインターフェース

ホストエントリパッケージの `moon.pkg` にインポートした後、サービス起動時に一度登録するだけで使用できる：

```moonbit
// サービス初期化時にデータベースとキャッシュの検出フックを登録する
@demo_db.register()

// 接続文字列（カンマ区切りの複数ピアノードアドレスに対応）を直接渡して検出を実行することも可能
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

インターフェースの戻り値は以下の通り：

- 入力が空、またはすべて空白項目の場合は `"skipped"` を返す

- すべてのピアノードを順に解析し、`@pg.PeerClient::connect`（`SELECT version()` を実行）または `@vk.PeerClient::connect`（`@vk.ping` を実行）を呼び出す。最初のノードに到達できない場合は、自動的に次のノードへ切り替わる

- 検出が成功した場合は `"ok: <サーバーから返されたテキスト>"` を、失敗した場合は `"err: <エラーメッセージ>"` を返す

TLS・タイムアウト・認証などの追加接続パラメータは、[pg](https://atomgit.com/anydb/api/tree/main/pg) と [vk](https://atomgit.com/anydb/api/tree/main/vk) の URI パーサーを再利用する。
