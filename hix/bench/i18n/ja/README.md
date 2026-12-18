# hix/bench

`hix` RPCフレームワークのマイクロベンチマークおよびエンドツーエンドスケジューリング性能テストスイート。ワイヤープロトコルのエンコード/デコード、Cookieエンコード、サーバー側の並列リクエストディスパッチを網羅し、Rustネイティブの`hix`参照実装と比較する。

主要コンポーネントは [hix/core](https://github.com/anydb-run/api/tree/main/hix/core)、[hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire)、[hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) を参照してください。

## 実行方法

Native または Wasm-GC 環境でリリース版ベンチマークを実行：

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Native、Wasm-GC、Rust 対照グループの全ベンチマークを実行し、集計結果を出力：

```bash
bun ./hix/bench/script/run.js
```

## 評価項目

- `frame_encode_16` / `frame_encode_into_16`：バッチレスポンスフレームの独立エンコードとバッファ再利用エンコード
- `frame_decode_16` / `frame_decode_view_16`：バッチレスポンスフレームの全量デコードとゼロコピービュー走査
- `call_li_roundtrip_8`：`CallLi` バッチリクエストの `icode` エンコード/デコードとパラメータ検証の往復
- `b64url_roundtrip_64`：デバイス Cookie の base64url エンコード/デコードスループット
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`：単発ユニャリコール、並列バッチコール、サーバー側ストリームプッシュのエンドツーエンドスケジューリング
- `cookie_i_existing`：`CookieI` ミドルウェアをマウントし、有効なデバイス Cookie を付帯させた RPC チェーン全体の処理時間
