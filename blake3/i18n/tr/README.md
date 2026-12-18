# blake3

BLAKE3 kriptografik karma ve parçalı Merkle alt ağaç doğrulama kütüphanesi; arayüz ve davranış olarak Rust [b3_tree](https://github.com/u220/b3_tree) spesifikasyonuyla uyumludur.

Bir seferlik karma, akışsal artımlı özet, XOF keyfi uzunluklu genişletilmiş çıktı, anahtarlı mesaj kimlik doğrulaması, bağlam anahtarı türetme, her blok alt karma geri çağırması ve akışsal parça birleştirme (`Merger`) desteği sunar; Native hedeflerinde ARMv8 NEON ile x86_64 AVX-512F+BW / AVX2 çalışma zamanı dağıtımını etkinleştirir, Wasm hedeflerinde SIMD128 paralel sıkıştırmayı etkinleştirir, Wasm-GC ve JS hedeflerinde sıfır tahsisli skaler yazmacık uygulaması çalıştırır.

## Kullanım örnekleri

`moon.pkg` dosyasına dahil edin:

```moonbit
import {
  "anydb/api/blake3",
}
```

Standart özet, anahtarlı karma ve parça bazında artımlı birleştirmeyi hesaplayın:

```moonbit
// Standart tek seferlik karma ve dilim karma işlemleri
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Anahtarlı kimlik doğrulaması ve bağlam anahtarı türetme
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Her blok alt karma değerini tek seferde çıktı olarak verir; kesintisiz aktarım ve parça doğrulama için kullanılır
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Ofset konumundaki tek bir veri bloğunun alt karma değerini bağımsız olarak hesaplayıp ardından sıralı birleştirmeyle kök karmayı yeniden oluşturur
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Akışsal artımlı karma, her blok alt karma geri çağırması ve akışsal kök birleştirme:

```moonbit
// Standart akışsal yazma ve genişletilmiş çıktı (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Akışsal olarak yazar ve blok sınırlarında alt karma geri çağrmasını tetikler
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Akışsal birleştiriciyi kullanarak alt karmaları sırayla ekleyip kök karmayı yeniden oluşturur
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Arayüz açıklaması

### Temel özet ve anahtar modları

- `empty_hash()`: Boş girdiye karşılık gelen standart BLAKE3 özetini döndürür
- `hash(data)`: `BytesView` için standart özet hesaplar
- `hash_xof(data, out_len)`: Belirtilen bayt uzunluğunda genişletilebilir çıktı özetini oluşturur
- `keyed_hash(key, data)`: Anahtar kullanarak BLAKE3-MAC hesaplar
- `derive_key(context, key_material)`: Alan ayrımı bağlam dizgesine dayalı anahtar türetir
- `hash_uint64_block(m0, ..., m15, block_len)`: Mesaj yazmacıklarına yüklenen tek bir bloğa sıfır tahsisli sıkıştırma uygular ve küçük uçlu ilk 64 bit tamsayısı döndürür

### Parçalı alt ağaçlar ve paralel birleştirme

- `hash_with(data, on_block, block_size?)`: 2'nin kuvveti olan blok boyutlarına göre dolaşarak her blok için `(offset, block_len, sub_hash)` çıktısı verir ve kök karmayı döndürür
- `hash_blocks(data, block_size?)`: `(root_hash, block_hashes)` demetini döndürür
- `part_hash(offset, is_only, data, block_size?)`: `offset` hizalı konumdaki tek bir blok verisinin alt karma değerini bağımsız olarak hesaplar (toplam uzunluk tek bloğu geçmiyorsa `is_only = true` yapılır)
- `merge_root(hashes)`: Sıralı blok alt karmalarını tek seferde birleştirerek kök özetini yeniden oluşturur
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`; alt karmaları akışsal ve artımlı olarak birleştirir

### Akış Tabanlı Artımlı Hesaplama ve Sabitler

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: Çeşitli akışsal karma oluşturucularını oluşturur
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: `BytesView` verisini artımlı olarak ekler, özet çıkartır veya durumu sıfırlar
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: Standart uzunluk sabitleri
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`; `message()` metodu sağlar

## Performans Değerlendirmesi

${ ./bench.md }

Değerlendirme kaynak kodu ve çizim betikleri [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench) adresinde bulunur.
