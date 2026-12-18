# ihash

AESラウンド関数と多層SIMDツリー折り畳みを基盤とする高速ハッシュ、XOF、およびジャンプ可能なキーフローライブラリ。Rust [ihash](https://github.com/u220/ihash) プロトコルと動作が整合し、各ターゲットバックエンドで出力ビットが一致します。

NativeターゲットではARMv8 Crypto AESとx86_64 AVX-512 VAES / AES-NIを採用（実行時に自動選択し、ハードウェア命令を欠くプロセッサではスカラー版にフォールバックして互換性を確保）。WasmターゲットではSIMD128 VPERM AESを有効化し、Wasm-GCおよびJSターゲットではヒープ割り当てを一切行わないT-Table AESを実行します。多幅ダイジェスト、`Hasher`によるインクリメンタルハッシュ、`seek` / `fork`をサポートする`Stream`キーフローリーダーを提供します。

## 使用例

`moon.pkg`で導入：

```moonbit
import {
  "anydb/api/ihash",
}
```

複数のビット幅のダイジェストを計算し、インクリメンタルに書き込み、決定論的なキーフローを派生します：

```moonbit
// 64ビットと256ビットのダイジェストを一度に計算
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// 複数のスカラー値とバイトスライスをインクリメンタルにストリーム書き込み
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// ランダムアクセス（seek）と分岐（fork）が可能なキーフローを作成
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## インターフェース説明

### ダイジェスト計算

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`：ゼロコピーの`BytesView`を受け取り、オプションで`seed`を指定して、異なる幅のリトルエンディアンダイジェストを計算します
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`：`FixedArray[Byte]`向けのゼロコピーダイジェストインターフェース

### インクリメンタル書き込みとストリームキー

- `Hasher`：`Hasher(seed?)`、`reset()`、`write_byte`、`write_uint16`、`write_uint32`、`write_uint64`、`write_uint128`、`update(view)`、`finalize`、`finalize_uint128`
- `Stream`：`Stream(data, seed?)`、`from_root(root)`、`root()`、`position()`、`seek(pos)`、`fork(label)`、`fill(dst, offset?, length?)`、`fill_uint64(dst, offset?, length?)`、`xor_in_place(buf, offset?, length?)`、`next_uint64()`

## パフォーマンス評価

${ ./bench.md }

評価用ソースコードとプロットスクリプトは [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench) を参照してください。
