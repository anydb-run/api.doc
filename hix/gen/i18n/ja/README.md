# hix/gen

`hix` RPCコードジェネレータ。サーバーサイドのAPIソースコードからMoonBitのルーティング配信コードとフロントエンドのJS/TS呼び出しスタブを自動生成します。

指定ディレクトリ内のMoonBitの`pub async fn`インターフェースと`#icode._`データ型をスキャンし、安定した数値の関数IDを自動的に割り当て・永続化します（削除済み関数のプレースホルダも保持）。同時に`icode`エンコード/デコード、サーバーサイドの`RpcHandler`アダプタ、フロントエンドの型宣言を出力します。

サーバーサイドの実行時環境は[hix/core](https://github.com/anydb-run/api/tree/main/hix/core)を、プロトコル定義は[hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire)を参照してください。

## 実行方法

このツールはNativeターゲットでのみビルド・実行可能です。コマンドライン引数でスキャンディレクトリと出力パスを指定します。

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

よく使うコマンドライン引数の説明：

- `--api <dir>`：スキャン対象のAPIグループのルートディレクトリ。デフォルトは`api`
- `--gen <dir>`：生成されるMoonBit配信コードの出力ディレクトリ。デフォルトは`gen`
- `--js <dir>`：生成されるJSと`.d.ts`クライアントコードのディレクトリ。デフォルトは`web/ui`
- `--pkg-prefix <mod/path>`：APIグループパッケージの完全なモジュールプレフィックス（必須。例：`anydb/api/demo/app/api`）
- `--write-pkg`：`<gen>/moon.pkg`を強制的に上書きします（デフォルトではこのファイルが存在しない場合にのみ作成）
- `-h` / `--help`：コマンドラインの使用方法を表示します

## スキャン規約と生成物

### 識別されるパラメータの役割

ジェネレータは`pub async fn`のパラメータ型に基づき、実行時コンテキストの注入またはオンラインパラメータのデコードを自動的に行います。

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`：リクエストコンテキストとレスポンスヘッダー/Cookieの書き込みハンドルを注入します（`SetCookie`または`SetHeader`を宣言すると自動的に`writes_head: true`がマークされます）
- `@core.StreamTx[T]`：関数をストリーミングエンドポイントとしてマークし（`is_stream: true`）、ストリーミング送信ラッパーを適用します
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`：必要に応じて非同期抽出器を注入し、フロントエンドの対応する認証または認証コードバインディングを生成します
- その他の通常パラメータ：オンライン入力パラメータとして処理し、対応する`icode`デコーダを生成します

### 生成ファイルの説明

- `<api>/<group>/*.icode.mbt`：APIソースコード内で`#icode._`とマークされた型に対してエンコード/デコード処理を生成します
- `<gen>/func.mbt`：`FUNC_<GROUP>_<FUNC>`定数マッピングと`// removed: ...`形式の過去削除済み関数のプレースホルダコメントを永続化します
- `<gen>/<group>.mbt`と`<gen>/<group>.icode.mbt`：各グループの`RpcHandler`実装、サービスコンストラクタ、複数パラメータデコーダを生成します
- `<gen>/mount.mbt`と`<gen>/moon.pkg`：`PUT /<group>`ルートをすべて一括マウントする`mount`関数とパッケージ依存関係リストを生成します
- `<js>/<Group>.hix/api.js`と`api.d.ts`：グループごとにフロントエンドの`icode`エンコード/デコードと呼び出しインターフェースを出力します
