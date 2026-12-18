# conn

PostgreSQL と Valkey で共有される低レイヤー接続エンジン。全二重マイクロバッチマージ Leader-Follower パイプライン、キー単一フライト接続キャッシュプール、および有界セマフォ接続プールを提供する。

全二重ソケットの読み書き、非同期ライトマージ、`@rt.pause()` バッチフラッシュ、Leader-Follower 応答デコードディスパッチ、並行キャンセルスキップ、および排他トランザクションゲートを同一パッケージに集約し、上位プロトコルクライアントがフレーム解析とセマンティクスレイヤーに集中できるようにする。低レイヤーのスライディングストリーミングリードバッファ `ReadBuf` は [buf](https://github.com/anydb-run/api/tree/main/buf) にある。

## 使用例

`moon.pkg` でインポート：

```moonbit
import {
  "anydb/api/conn",
}
```

伝送層とプロトコルコーデックアダプターを基盤に汎用全二重パイプラインを構築し、接続プール内でノードアドレス別に接続を再利用する：

```moonbit
// Codec 経由でリクエストおよびレスポンスフレームストリームプロトコルを適応
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// 全二重並行実行、内部で隣接リクエスト書き込みを自動的にマイクロバッチマージ
let reply = pipe.execute(wire_bytes, req)

// アドレス別に接続をキャッシュ、並行初回接続を自動的に単一フライトマージ
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## 設計と性能

- マイクロバッチライトマージ：ライト相互排他ロック下でまず送信待ちフレームをキャッシュし `@rt.pause()` により現在のマイクロタスクスケジューリングスライスを明け渡し、同一ラウンドの並行コルーチンが提出したメッセージを単一ライトにマージする。上限は `WRITE_COALESCE_LIMIT` により制約され、システムコールとエッジランタイムとの往復を削減する
- Leader-Follower リード収束：同一時点でリーダーコルーチン 1 つのみが転送ストリームを読み、先頭リクエストへ順次配信するかキャンセル済みリクエストをスキップする。完了または終了前に次の待機者をウェークアップし、リーダー間の並行競合とパイプラインのズレを避ける
- トランザクション排他ゲート：`with_exclusive` がトランザクションまたはバッチ操作の収束まで後続の通常並行リクエストをブロッキングし、他のコルーチンの書き込みがトランザクションストリームに混入することを防ぐ

## インターフェース説明

### プロトコルアダプターと全二重パイプライン

- `Codec[Req, Resp]` と `StepResult[Resp]`：`feed`、`step`、`on_fatal` によりチャンクバイナリ入力とリクエスト完了判定をデカップル；`StepResult` は `NeedMore`、`Done(Resp)`、`Failed(Error)` を含む
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`：全二重通信コネクションパイプラインを作成
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`：バイトスライスを投入するか、共有 `@buf.ByteBuf` に直接書き込んで応答を待機
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`：排他的トランザクションゲート制御、プッシュフレームの単ステップポンプ、および書き込みキューのアイドル待機
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`：パイプラインの状態照会と障害収束

### コネクションプールとエラー分類

- `Pool(is_closed~, close_conn~, closed_error~)`：キーごとの単一フライト再利用コネクションプール。`acquire(key, open)`、`get_if_live(key)`、`invalidate(key)`、`close_all()`、`is_closed()`、`length()` を提供
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`：セマフォベースの上限付きコネクション貸出プール。返却時の健全性チェックに対応し、`with_conn(f)`、`idle_count()`、`total_count()`、`is_closed()`、`close()` をサポート
- `classify_error(err)` と `ErrKind`（`Closed`、`Timeout`、`Transport(String)`、`Other`）：低レベルエラーを統一エラー種別へ分類

ソースコードとテストは [conn](https://github.com/anydb-run/api/tree/main/conn) を参照。
