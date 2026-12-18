Apple M2 Max（ARM64 / ARMv8 NEON）および AMD Ryzen AI Max+ 395（x86_64 / AVX2 + AVX-512）をベースに、`@color` と C の `libwebp` における標準解像度および高解像度での RGB8 / RGBA8 と YUV420 の相互変換、ならびに双線形クロマアップサンプリングのスループットを比較：

![MoonBit color と C libwebp のスループット比較](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- フォワード変換（`rgb_to_yuv_512` および `rgba_to_yuv_1080p`）：複数ピクセルのグループ化ベクトル読み込みと整数固定小数点行列積和（MAC）を採用し、Native バックエンドでは NEON / AVX2 環境でクロマサブサンプリングを統合
- 逆変換双線形アップサンプリング（`yuv_to_rgb_512` および `yuv_to_rgba_1080p`）：`libwebp` 内の `WebPPictureYUVAToARGB` 参照パスと比較し、BT.601 出力のビット一致を維持
- Wasm-GC ターゲットでは、ゼロ分岐 LUT 検索とスキャンライン展開によりピクセル単位の乗算クリッピングを置き換え、クロスプラットフォームでの決定性と実行速度の両立を図る
