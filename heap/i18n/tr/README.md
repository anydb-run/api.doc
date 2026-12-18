# heap

Tamamen MoonBit ile yazılmış, harici bağımlılığı olmayan, genel amaçlı ikili minimum yığın ve indekslenebilir minimum yığın kütüphanesi; Native, Wasm-GC, Wasm ve JS hedeflerini destekler.

`MinHeap` hafif bir öncelik kuyruğu ve doğrusal zamanda Floyd yığın kurulumu sunar; `IndexedHeap`, nesil ve dönem doğrulamalı `Handle` sayesinde herhangi bir elemanın logaritmik zamanda silinmesini ve önceliğinin güncellenmesini destekler; asenkron zamanlayıcı görevlendirmesi ve bağlantı boşta bırakma işlemleri için uygundur.

## Kullanım örnekleri

`moon.pkg` dosyasına dahil edin:

```moonbit
import {
  "anydb/api/heap",
}
```

Standart minimum yığın ve dinamik olarak silinip değiştirilebilen indeksli minimum yığın kullanımı:

```moonbit
// Doğrusal zamanda yerinde yığın kurulumu ve en küçük elemanı çıkarma
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Önceliği istenildiği zaman iptal edilebilen veya ayarlanabilen görev tutamaklarını yönetmek için IndexedHeap kullanımı
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Tasarım ve özellikler

- Aşağı ve yukarı filtrelemede boşluk kaydırma yöntemi kullanılarak her takasta diziye yazma sayısı azaltılır.
- `IndexedHeap`, dahili depolamayı yeniden kullanmak için boş yuva yığınından yararlanır ve eleman kaldırıldığında referansları anında sıfırlayarak GC toplamasına olanak tanır.
- `Handle`, yuva nesli ve sıfırlama dönem bilgilerini taşıyarak silinmiş veya temizlenmiş tutamakların yeni yazılan girdiler üzerinde yanlış işlem yapmasını engeller.

## Arayüz açıklaması

### Genel amaçlı minimum yığın

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: `Compare` veya özel bir karşılaştırıcıya göre boş bir yığın oluşturur.
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: Doğrusal zamanda yığın kurar.
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: Yığına ekleme, yığından çıkarma ve tek adımda tepe elemanını değiştirme (aşağı filtreleme) işlemleri.

### İndeksenebilir minimum yığın

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: İndeksli minimum yığın oluşturur.
- `push(val)`: Elemanı ekler ve konumlandırmak için kullanılabilecek opak bir `Handle` döndürür.
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: En küçük girdiyi sorgular veya çıkarır.
- `remove(handle)` / `update(handle, val)`: Tutamak aracılığıyla düğümü logaritmik zamanda siler veya günceller ve yığın sırasını yeniden düzenler; tutamak geçersiz olduğunda `None` döndürür.
- `length()` / `is_empty()` / `clear()`: Eleman sayısını sorgular ve yığını temizleyerek sıfırlar (eski tutamakları geçersiz kılar).

Kaynak kod ve testler için [heap](https://github.com/anydb-run/api/tree/main/heap) adresine bakın.
