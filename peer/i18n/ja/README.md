# peer

マルチピア型環境向けの汎用高可用性接続管理ライブラリ。負荷分散戦略の選択、指数バックオフによる冷却・サーキットブレーカー、単独再接続の統合、インターリーブ・ヘッジ接続、およびべき等に安全なフェイルオーバーを提供します。

複数のピア PostgreSQL、Valkey、または任意のステートレスサーバーノードを備えた環境に適しています。接続管理と読み書きの安全戦略を分離し、呼び出し側が明示的に操作のべき等性（`retry=true`）を指定し、かつ失敗原因がトランスポート層の切断である場合にのみ再接続と再試行を実行することで、書き込みコマンドの静かな再実行を回避します。

## 使用例

`moon.pkg` 内でインポートします：

```moonbit
import {
  "anydb/api/peer",
}
```

マルチピアリスト、平滑加重ラウンドロビン戦略、インターリーブ・ヘッジ遅延を設定します：

```moonbit
// ピア文字列を解析（ポートが明示されていない場合は default_port を使用）
let p1 = @peer.Peer::parse("10.0.0.1:6379", default_port=6379, weight=2)
let p2 = @peer.Peer::parse("10.0.0.2", default_port=6379, weight=1)

let conf = @peer.PeerConfig(
  [p1, p2],
  balance=@peer.Balance::RoundRobin,
  hedge_ms=50,
)
let mgr = @peer.PeerManager::connect(
  conf,
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  peer => open_backend(peer),
)
defer mgr.close()

// 読み取り専用またはべき等操作でのみ retry=true を有効にし、切断後に次のピアへ切り替えて再試行することを許可
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## アルゴリズムとパフォーマンス

- 負荷分散：`Order` は等重みで冷却中ノードがない場合、ソートをスキップする高速パスをサポート。`RoundRobin` は平滑加重ラウンドロビンと単一ノードの定数時間高速パスを実装し、優先度レベルに応じて高重みトラフィックを均等に分散。`Random` はゼロ以外の重みの累積値に基づくサンプリング
- 指数バックオフ冷却：連続失敗したピアに対して倍増する冷却時間でアクセスを回避し、上限は `max_cooldown_ms` で制限。再接続に成功すると冷却カウントをリセット
- インターリーブ・ヘッジ接続：`hedge_ms` が正の場合、メイン接続試行がヘッジしきい値を超えても接続が確立されない場合、事前にバックアップノードを起動して接続競争を開始し、先に成功した側が接続を引き継ぎ遅い側をキャンセル
- 並行単独再接続：[singleflight](https://github.com/anydb-run/api/tree/main/singleflight) を再利用し、複数のコルーチンが同時に切断再接続をトリガーした場合、自動的に単一の接続試行に統合

## インターフェース説明

### ノード解析と選択戦略

- `Peer(host, port, weight?, priority?)`、`Peer::parse(raw, default_port~, weight?, priority?)`、`Peer::parse_many(raws, default_port~, weight?, priority?)`：ピアノードの定義と一括解析。IPv4、ドメイン名、`[IPv6]:port` 形式に対応
- `Balance`：`Order`、`Random`、`RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`：`select()`、`at(idx)` / `get(idx)`、`length()`、`mark_fail(idx)`、`mark_ok(idx)`

### ヘッジ接続と接続マネージャー

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`：ピア集合とバックオフ・ヘッジの設定
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`：`PeerSet` の選択シーケンスに従い、逐次的またはヘッジ並列の接続試行を発行
- `PeerManager[C]`：`connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`、`acquire()`、`run_with_retry(retry~, is_transport_err, f)`、`reconnect()`、`active_peer()`、`is_closed()`、`close()`
- `PeerError`：`InvalidPeerConfig(String)`、`NoAvailablePeer(String)`、`PeerClosed`。`message()` メソッドを提供

## ローカルコンテナでのテスト

ディレクトリ内のコンテナ設定を使ってノードダウンとリアルタイム切り替えをシミュレートできます。[peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml) を参照してください。
