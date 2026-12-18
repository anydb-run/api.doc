Apple M2 Max（ARM64）と AMD Ryzen AI Max+ 395（x86_64）を基に、デフォルトのキャンバスサイズで `@captcha`（Native C/SIMD と Wasm-GC）および Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) の生成・レンダリング・検証スループットを比較：

![MoonBit captcha と Rust captcha_verify のスループット比較](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- 完全な生成フローにおいて、パーティクルレンダリングと動的 WebP 符号化の所要時間をそれぞれ計測。Native バックエンドでは構造体配列によるパーティクル位相、NEON / AVX2 によるスカイライト描画、分岐なしの光斑アンチエイリアシングを有効化
- 座標推定（`targets`）とクリック検証（`verify`）は BLAKE3 と WyRand の状態計算のみを伴い、ピクセルバッファの符号化・復号は不要
- Wasm-GC と Native は、同一の設定・ソルト・シード下で座標ごとに一致するヒット位置を出力
