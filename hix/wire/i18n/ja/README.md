# hix/wire

`hix` RPC バイナリワイヤプロトコル定義とゼロコピーフレームのエンコード・デコードライブラリ。

クライアントのバッチリクエスト `CallLi`（`icode` エンコード）とサーバーのストリーミングレスポンスフレーム `Frame` のワイヤ形式を定義。符号なし可変長整数 LEB128 のエンコード・デコード、ステート列挙型マッピング、およびバッチ境界の検証を内蔵。

ランタイムスケジューリングの実装は [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) を参照。

## 使用例

`moon.pkg` でインポート：

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

バッチリクエストを検証し、レスポンスフレームをエンコード・デコード：

```moonbit
// 拡張データを含むバッチコールを構築し境界を検証
let batch = @wire.CallLi(
  [1U],
  [7U],
  [b"\xaa\xbb"],
  extra_li=[@wire.CallExtra(CaptchaAnswer, b"ans")],
)
if batch.check() is None {
  let req_bytes = batch.icode_encode()
  let decoded_req = @wire.CallLi::icode_decode(req_bytes)
  ignore(decoded_req)
}

// レスポンスフレームをエンコードしてストリーム形式で走査
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## インターフェース説明

### バッチリクエストと拡張

- `CallLi(id_li, func_li, arg_li, extra_li?)`：1 回の HTTP リクエストで送信するバッチコール記述。`icode_encode()`、`icode_decode(bytes, limit?)`、および `check(batch_limit?, max_arg_len?, max_body_len?)` によるパラメータ妥当性検証に対応
- `CallExtra(ExtraKind, Bytes)`：バッチリクエスト全体に付加される拡張ペイロード。フィールドは `kind` と `data`
- `ExtraKind`：拡張タイプの列挙型。現在 `CaptchaAnswer` と `to_byte()` 変換メソッドが提供される
- `EXTRA_CAPTCHA_ANSWER`：CAPTCHA 回答拡張タイプのバイト定数
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`：1 バッチあたりのデフォルトコール上限、1 パラメータのデフォルト長さ上限、およびデフォルトのリクエストボディ全体上限

### レスポンスフレームとステートマシン

- `Frame(call_id, state, payload)`：1 件の RPC レスポンスフレーム構造。形式は `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`：`Bytes` としてエンコードするか、`@buf.ByteBuf` に直接追加書き込み
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`：指定オフセットから 1 フレームをデコードするか、ゼロコピーペイロードスライスを取得。次のフレームのオフセットを返す
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`：すべてのレスポンスフレームをデコードするか、フレームごとにコールバックで走査（コールバックが `false` を返すと早期終了）
- `State`：フレームステートの列挙型。`Ok`、`StreamItem`、`StreamEnd`、`Err`、`Captcha`、`NeedSignin`、`NoPermission`、`RateLimit`、`Timeout`、`MissFunc`、`ArgsInvalid`、`BatchLimit`、`Internal`、`MiddlewareErr` を含む。`to_byte()`、`from_byte(b)`、および `is_terminal()` を提供
- `FrameError`：フレームデコードエラーの型。`Truncated`、`Overflow`、`NonMinimalVarint`、`BadState(Byte)`、および `message()` を含む
