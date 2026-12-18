Apple M2 Max（ARM64 / ARMv8 Crypto）と AMD Ryzen AI Max+ 395（x86_64 / AVX-512 VAES + AES-NI）を基盤に、`@ihash`、Rust の [ihash](https://github.com/u220/ihash)、および MoonBit 標準ライブラリ `@builtin.Hasher` について、各種サイズのメッセージおよび CTR キーストリームパディング条件下のスループットを比較：

![MoonBit ihash と Rust ihash、標準ライブラリのスループット比較](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- 短メッセージ区間（`hash_16b` から `hash_256b`）：呼び出し規約、スタックフレームの準備、および単ラウンド AES フォルダリングの固定オーバーヘッドを重点的に測定
- 中・大メッセージ区間（`hash_1k` から `hash_1m`）：Native ターゲットはマルチチャネルの HW 命令パイプラインで入力ブロックを並列フォールドし、メモリアクセスおよびデコード帯域幅の上限を引き出す
- `stream_1m`：`Stream::fill` が HW 命令による AES-CTR キーストリームのバッチ生成において得られる出力スループットを評価
- Wasm-GC ターゲットではヒープ割り当てゼロの T-Table AES 実作を実行し、Native および Rust の参照実装とのビット単位一致を保証
