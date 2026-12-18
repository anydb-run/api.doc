# color

画像コーデック向け BT.601 色彩空間変換と双線性クロマ上サンプルライブラリ。バックエンドごとに ARMv8 NEON、x86_64 AVX2 / AVX-512（Native ランタイムディスパッチ）、Wasm SIMD128、ゼロブランチ LUT 参照（Wasm-GC / JS）を個別に有効化し、各ターゲットの出力ビットは一致する。

RGB8 / RGBA8 からマクロブロックアライメント YUV420 への変換（`rgb_to_yuv420`、`rgba_to_yuv420`）、YUV420 フルフレームおよび行ごとの双線性クロマ上サンプルによる RGB8 / RGBA8 復元（`yuv420_to_rgb`、`yuv420_to_rgba`、`yuv420_fancy_row_to_rgb`、`yuv420_fancy_row_to_rgba`）、そして飽和クリップと輝度計算ユーティリティを含む。

## 使用例

`moon.pkg` で以下をインポート：

```moonbit
import {
  "anydb/api/color",
}
```

RGB8 画像を YUV420 プレーンにエンコードし、上サンプルして RGBA8 に復元する：

```moonbit
// RGB8 入力と Y/U/V 出力プレーンを準備
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// RGB8 を変換して YUV420 プレーンを埋める
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// 双線性クロマ上サンプルにより RGBA8 ピクセルを復元（Alpha は 0xFF で充填）
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## インターフェース説明

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`：整数を `[0, 255]` に飽和クリップし、単一ピクセルの BT.601 studio-swing 輝度計算
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`：紧致またはストライド付き RGB8 / RGBA8 をマクロブロックエッジパディング付き Y/U/V プレーンへ変換
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`：フルフレーム YUV420 の双線性クロマ上サンプルによる RGB8 / RGBA8 変換
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`：行単位で上下クロマコンテキストを結合し、ストリーミング上サンプルで RGB8 / RGBA8 を復元

## パフォーマンス評価

${ ./bench.md }

評価ソースコードとプロットスクリプトは [color/bench](https://github.com/anydb-run/api/tree/main/color/bench) を参照。
