# hix/core

`hix` サーバー側RPCコアランタイム。一括リクエストのデコード、サブ呼び出しの並行スケジューリング、完了順での応答フレームのストリーミング書き戻しを担います。

応答ヘッダー書き込みバリアにより `Set-Cookie` と応答ヘッダーの書き込みを調整し、一括コンテキストキャッシュにより同一バッチ内の認証情報や検証コードなどの非同期抽出結果を再利用し、クライアントの切断時やタイムアウト時には未完了タスクを自動的にキャンセルします。

オンライン通信プロトコルの定義は [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire)、HTTPサービス基盤は [http/srv](https://github.com/anydb-run/api/tree/main/http/srv) を参照してください。

## 使用例

`moon.pkg` でインポートします：

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

`RpcHandler` を実装し、HTTPサービスとしてマウントします：

```moonbit
priv struct MyApi {
  ext_user : @core.ExtKey[String]
}

impl @core.RpcHandler for MyApi with fn func_meta(_self, func_id) {
  match func_id {
    1U => { is_stream: false, writes_head: false, name: "echo", }
    2U => { is_stream: false, writes_head: true, name: "signin", }
    3U => { is_stream: true, writes_head: false, name: "ticks", }
    _ => @core.FuncMeta::default()
  }
}

impl @core.RpcHandler for MyApi with fn call(self, ctx, func_id, _call_id, arg, tx) {
  match func_id {
    1U => {
      // 同一バッチ内の複数呼び出しは同じ抽出器の結果を共有します
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // writes_head を宣言すると、応答ヘッダーとCookieを安全に書き込めます
      @core.SetCookie(ctx).set_max("sid", "tok")
      @core.SetHeader(ctx).set("X-Role", "member")
      tx.send_ok("ok")
    }
    3U => {
      let stx : @core.StreamTx[UInt32] = @core.StreamTx(tx)
      for i in 0U..<5U {
        if !stx.send(i) {
          break
        }
      }
      tx.send_status(StreamEnd)
    }
    _ => tx.send_status(MissFunc)
  }
}

// ルーターにマウントし、バッチ処理パラメータを設定します
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## インターフェース説明

### サービスのスケジューリングと設定

- `RpcHandler`：サービスエンドポイントのディスパッチ特性。`func_meta(func_id)` と非同期の `call(ctx, func_id, call_id, arg, tx)` を含みます
- `FuncMeta`：関数の静的スケジューリングメタデータ。`is_stream`、`writes_head`、`name` フィールドを含み、`FuncMeta::default()` でデフォルト値を構築できます
- `RpcConfig`：バッチ制限とタイムアウト設定。`batch_limit`、`max_arg_len`、`max_body_len`、`call_timeout_ms`、`stream_timeout_ms`、`head_barrier_timeout_ms` を含みます
- `RpcConfig::max_raw_len()`：メタデータのオーバーヘッドを含むリクエストボディのバイト上限を計算します
- `RpcService(handler, cfg?)`：`RpcHandler` を `@srv.Service` としてラップし、`PUT` 一括リクエストを受信してフレームをストリーミング返却します
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`：応答ヘッダー書き込みバリアのデフォルト待機タイムアウト（ミリ秒）

### バッチコンテキストと抽出器

- `Ctx(req, extra_li?, resp_headers?)`：1回のHTTP一括リクエストで共有される実行コンテキスト
- `Ctx::extract(key, loader)`：型付きキー `ExtKey[T]` により同一バッチ内で `loader` を1回だけ実行し、結果またはエラーをキャッシュします
- `ExtKey()`：グローバルに一意なバッチ抽出器の型キーを割り当てます
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`：基盤リクエストヘッダー、ドメイン、解析済みのクライアントIP、リクエスト属性、環境変数を読み取ります
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`：種別バイトによりバッチ拡張ペイロードまたは検証コードの回答を読み取ります
- `Ctx::resp_headers()`：書き込みバリアの解放後に送出される応答ヘッダーの集合を取得します
- `ClientIp` / `extract_client_ip(ctx)`：`@mw.RealIp` またはピアアドレスから解析されたクライアントIPを抽出し、`to_string()` で文字列に変換します
- `SetHeader(ctx)`：`set(name, value)` と `append(name, value)` を提供し、応答ヘッダーを書き込みます
- `SetCookie(ctx)`：`set(attr)`、`set_max(name, value, domain?)`、`del(name, domain?)` を提供し、`Set-Cookie` を書き込みます

### 応答フレームとストリーミング送信

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`：成功ステータスフレームと `icode` 符号化された戻り値を送信します
- `FrameTx::send_err(err)`：業務エラーフレームと `icode` 符号化されたエラー値を送信します
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`：指定されたプロトコルステータスフレームを送信し、書き込みバリアを自動的に解放します
- `FrameTx::release_head()` / `FrameTx::is_closed()`：書き込みバリアを手動で解放する、またはクライアントが切断済みか検出します
- `StreamTx(tx)`：`FrameTx` をラップするサーバー側ストリーミング送信器。`send(item)`、`send_raw(payload)`、`is_closed()` を提供します
- `StatusError`：抽出器または補助ロジックがスローするステータス例外。`Status(@wire.State, Bytes)`、`from_state(state)`、`with_payload(state, val)`、`message()` を含みます
