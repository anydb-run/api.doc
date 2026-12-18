Apple M2 Max（ARM64 / macOS）と AMD Ryzen AI Max+ 395（x86_64 / Linux）を基盤とし、Native と Wasm-GC の release ターゲット下で `@buf.ByteBuf`、`@buf.ReadBuf` および MoonBit 公式標準ライブラリ `@buffer.Buffer`（`moonbitlang/core/buffer`）の読み書き・カプセル化スループットを比較：

![MoonBit の buf と標準ライブラリの buffer のスループット比較](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` と `push_u64_le_4k`：リトルエンディアン整数の連続書き込みにより、単一配列の拡張戦略とインラインバイトパッキングの書き込みオーバーヘッドを検証
- `push_bytes_64k` と `frame_mux_4k`：大規模スライスの追加、およびヘッダー結合・プレースホルダー・`patch_uint32_le` によるインプレース再書き込みの再利用パスをカバー
- `push_utf8_4k`：ASCII の高速パスでエンコード済みバイトを直接一括コピーし、文字ごとのスキャンと重複する拡張を回避
- `find_byte_4k` と `find_crlf_4k`：`ReadBuf` が SWAR によるワード内バイトマスクで区切り文字を並列検出し、バイトごとの分岐判定を削減
