# pg

共有パイプとトランスポート層に基づき、ネイティブおよび Cloudflare Workers の `cloudflare:sockets` Wasm-GC ターゲットをサポートする、純粋な MoonBit 実装の非同期 PostgreSQL クライアント。

SCRAM-SHA-256 / MD5 / 平文認証、Direct TLS と StartTLS アップグレード、並行パイプリクエスト、`with_tx` による排他的自動ロールバックトランザクション、`@lru.Lru` ベースの容量固定プレコンパイル文キャッシュ、単一往復のキャッシュミス時プレコンパイル統合、`LISTEN` / `NOTIFY` 非同期通知チャネル、上限付き接続プール（`Pool`）、複数ピア間のフェイルオーバーとヘッジ接続（`PeerClient` と `ReadOnly`）に対応。

## 使用例

`moon.pkg` でインポート：

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

接続文字列で単一 PostgreSQL に接続し、並行クエリとトランザクションを実行：

```moonbit
// URI から構成を構築し、with_client で自動クローズを管理
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // 同一接続内でパイプを並行再利用し、プレコンパイルキャッシュをヒット
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // 排他トランザクション：関数でエラーが発生するか非同期キャンセルが起きた場合、protect_from_cancel を介して ROLLBACK を送信
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

複数ピア PostgreSQL ノード向けに高可用性ルーティングと読み取り専用再試行を有効化：

```moonbit
// カンマ区切りの複数ノード接続文字列の解析とヘッジ接続をサポート
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() は Executor インターフェースをカプセル化し、トランスポート切断時にフェイルオーバーして安全に再試行
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // 書き込みクエリが切断されても静かに再実行されることはない
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## 性能最適化設計

- 共有 [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` による全二重マイクロバッチ統合（`auto_pipeline` はデフォルト有効、`auto_pipeline` と `auto_pipeline_limit` で調整または無効化可能）：同一接続上の並行リクエストはスケジューラのマイクロバッチ書き込み統合で送信され、応答は Leader-Follower 読み取りコルーチン内で線順に振り分けられる
- アウトオブバンドのクエリキャンセルと可観測性：`Client` はハンドシェイク時に `BackendKeyData` を記録し、`cancel_query()` で `CancelRequest` を送信してサーバー側の低速クエリを中断可能。`cancel_on_timeout` による定期キャンセルと `on_query` フックによる SQL 実行時間の記録をサポート
- `COPY` ストリーミングインポート/エクスポート：排他チャネルを介して `copy_in` 一括書き込みと `copy_out` フレーム単位コールバック出力を同期。上限付き接続プール `Pool` と組み合わせて並行トランザクションを分離
- `@lru.Lru` によるプリコンパイル済み文キャッシュ、バイナリ結果列のデコード、および単一フライト重複排除：同一形状のSQLをパラメータOIDごとにシャーディングしてプリコンパイル済みハンドルをキャッシュする。初回のテーブル作成・キャッシュ投入時には `@pg_proto.supports_binary_result` に基づいて `result_formats` を事前計算し、キャッシュヒット実行時には、ネイティブのバイナリデコード能力を持つ列にはバイナリ結果形式を要求し、カスタムの `type_map` または日時列にはテキスト形式を維持する。同じSQLが並行してコールドスタートする場合は `@rt.Waiter` を介してプリコンパイル要求をまとめる。キャッシュ淘汰時には `Close(S)` メッセージを新しい文の単一往復に統合する
- トランザクション状態保護：`with_tx` の外で裸の `BEGIN`、`COMMIT`、`ROLLBACK` を送信することを阻止する。`with_tx` 内部で例外が発生した場合、または外部の `@rt.race` によるキャンセル時には、キャンセル不可領域で `ROLLBACK` を送り返す

## インターフェース説明

### 設定とスタンドアロンクライアント

- `Config::from_url(url)`：`postgres://` / `postgresql://` 接続文字列の解析。`sslmode`（`prefer` / `allow` は `tls_optional` を設定し、サーバーがTLSを拒否した場合は平文にフォールバック。`require` / `verify-*` はTLSを要求）、`sslrootcert`、`sslnegotiation=direct`、`application_name`、`connect_timeout`、`auto_pipeline` をサポートする。`Config` は追加で `cancel_on_timeout`、`on_query`、`query_timeout_ms`、`stmt_cache_capacity`、`dialer` の設定をサポートする
- `Client`：`connect(conf)`、`connect_with(tr, conf)`、`with_client(conf, f)`、`query`、`query_one`、`query_scalar`、`exec`、`simple_query`、`with_tx`、`ping()`、`copy_in`、`copy_out`、`backend_key`、`cancel_query`、`auto_pipeline_enabled`、`flush_count`、`is_idle()`、`is_closed()`、`in_transaction()`、`transaction_status()`、`server_parameter(name)`、`next_notification()`、`try_next_notification()`、`take_notices()`、`set_type_decoder`、`close()`、`close_graceful()`
- `Notification`：非同期通知構造体。`pid`、`channel`、`payload` を含む
- `Pool` / `PoolConfig` / `with_pool(conf, f)`：セマフォベースの有界非同期コネクションプール。`with_conn`、`with_tx`、`idle_count()`、`total_count()`、`is_closed()`、`close()` をサポートし、`Executor` を実装する
- `Executor`、`Tx`、`QueryResult`、`Row`：`Executor` の実装側は `query` と `simple_query` を提供するだけでよく、`query_one` と `exec` は `query` に基づいてデフォルト実装が提供されます

### 高可用性ピアクライアントとエラータイプ

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`：`node : Config` を使って単一ノードの設定テンプレートを再利用し、ピアノードの集合とバックオフ・ヘッジングのパラメータを組み合わせて [peer](https://github.com/anydb-run/api/tree/main/peer) によりスケジューリングされます
- `PeerClient`：`connect(conf)`、`with_peer(conf, f)`、`read_only()`、`exec`、`query`、`query_one`、`query_scalar`、`simple_query`、`with_tx`、`ping()`、`active_peer()`、`is_closed()`、`reconnect()`、`close()`
- `ReadOnly`：読み取り専用ルーティング用に `Executor` を実装し `query_scalar` を提供します。リポジトリロジックがピアのレプリカノードまたは同一マスターインスタンスを切り替えるために使用します
- `PgError`：`Transport(String)`、`Protocol(String)`、`Auth(String)`、`Server(@pg_proto.ServerError)`、`Decode(String)`、`Timeout`、`Closed`、`is_transport()` と `message()` メソッドを提供します

下位プロトコルのエンコード・デコードについては [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto) を参照してください。

## ローカルコンテナテスト

ディレクトリ内には2ノードの PostgreSQL SCRAM-SHA-256 テスト環境が含まれています。詳細は [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml) を参照してください。`ANYDB_LIVE_DOCKER=1` を設定して `moon test --target native pg` を実行すれば、実際のデータベースでのエンドツーエンド統合テストを実行できます。
