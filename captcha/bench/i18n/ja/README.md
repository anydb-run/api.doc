# captcha/bench

流れる光のパーティクルクリック認証コード生成、パーティクルレンダリング、WebPアニメーションエンコード、およびクリック検証のエンドツーエンド性能ベンチマークスイート。

コアライブラリは [captcha](https://github.com/anydb-run/api/tree/main/captcha) にあります。比較指標については、コアライブラリのドキュメントにある性能評価の章をご参照ください。

## 実行方法

NativeとWasm-GCのエンドツーエンドベンチマークを実行：

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

MoonBitとRustのエンドツーエンド比較ベンチマークを実行し、結果を生成：

```bash
bun ./captcha/bench/script/run.js
```

サンプリングおよび逆アセンブルツールを使用してホットスポット関数を分析：

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## 評価項目

- 完全生成チャレンジ：レイアウト計画、スカイライト補間、パーティクルレンダリング、およびWebPアニメーションエンコードの合計所要時間
- パーティクルレンダリングのみ：`targets`レイアウトと各フレームのパーティクルおよび背景の合成所要時間を分離して計測
- ターゲット導出のみ：純粋なBLAKE3とWyRandによる座標生成の所要時間を評価
- クリック検証：ストレージ消費量と円領域ヒット検証の所要時間を評価
