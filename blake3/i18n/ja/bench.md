Apple M2 Max（ARM64 / ARMv8 NEON）と AMD Ryzen AI Max+ 395（x86_64 / AVX-512F+BW + AVX2）を基に、連続入力、チャンク化されたサブツリー（`hash_blocks`）、および親ノードの統合（`merge_root`）における `@blake3`、公式 Rust `blake3`、そして [b3_tree](https://github.com/u220/b3_tree) のスループットを比較：

![MoonBit blake3 と Rust blake3、b3_tree のスループット比較](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- 短メッセージ（`hash_64b` から `hash_1k`）：単一チャンクのスカラレジスタパスで直接圧縮し、スケジューリングと SIMD のロード遅延を回避
- 複数チャンクと大規模メッセージ（`hash_16k` から `hash_4m`）：ネイティブターゲットは実行時にプロセッサの特性に応じて、ARMv8 NEON または x86 AVX2 / AVX-512 の複数チャンク並列圧縮カーネルをディスパッチ
- `hash_blocks_4m` と `merge_root`：固定サイズで Merkle サブツリーを分割し、ルートダイジェストをインクリメンタルに統合する際のスループットを評価。出力は `b3_tree` の仕様とバイト単位で一致
- Wasm-GC ターゲットではスカラレジスタパスを実行し、クロスプラットフォーム移植性と出力の一貫性を両立
