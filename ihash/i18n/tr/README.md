# ihash

AES tur fonksiyonları ve çok katmanlı SIMD ağaç katlama tabanlı yüksek hızlı karma, XOF ve atlanabilir anahtar akışı kütüphanesi; Rust [ihash](https://github.com/u220/ihash) protokolüyle uyumlu davranır ve tüm arka uç hedefleri için aynı bit çıktısını üretir.

Yerel hedefler ARMv8 Crypto AES ve x86_64 AVX-512 VAES / AES-NI kullanır (çalışma zamanında dağıtım; vektör komutları olmayan işlemciler için skaler geriye dönük uyumluluk). Wasm hedefleri SIMD128 VPERM AES'i etkinleştirir; Wasm-GC ve JS hedefleri sıfır yığın tahsisli T-Table AES ile çalışır. Çok genişlikli özetler, `Hasher` artımlı karma ve `seek` / `fork` destekli `Stream` anahtar akışı okuyucuları sunar.

## Kullanım örnekleri

`moon.pkg` dosyasına dahil edin:

```moonbit
import {
  "anydb/api/ihash",
}
```

Farklı bit genişliklerinde özetler hesaplayın, artımlı yazma yapın ve deterministik anahtar akışları türetin:

```moonbit
// 64 bit ve 256 bit özetleri tek seferde hesaplama
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Çeşitli skaler değerleri ve bayt dilimlerini artımlı akışa yazma
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Rastgele konumlandırılabilen (seek) ve dallanabilen (fork) anahtar akışları oluşturma
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Arayüz açıklaması

### Özet hesaplama

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: Sıfır kopyalamalı `BytesView` alır ve isteğe bağlı olarak `seed` belirterek farklı genişliklerde küçük ucu öncelikli özetler hesaplar
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: `FixedArray[Byte]` için sıfır kopyalamalı özet arayüzleri

### Artımlı yazma ve akış tabanlı anahtarlar

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Performans değerlendirmesi

${ ./bench.md }

Değerlendirme kaynak kodu ve grafik oluşturma betiği için [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench) adresine bakın.
