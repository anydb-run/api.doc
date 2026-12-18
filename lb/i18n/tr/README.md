# lb

Tamamen MoonBit ile uygulanmış yük dengeleme ve üstel geri çekilme algoritması kütüphanesi; sıfır harici bağımlılık, aynı anda Native, Wasm-GC, Wasm ve JS hedeflerini destekler.

Düzgün ağırlıklı döngüsel sorgulama, eşit olasılıklı ve ağırlıklı rastgele karıştırma ile sarsıntılı kesilmiş üstel geri çekilme algoritmalarını ayrıştırır; sistem saati veya rastgelelik kaynağına bağlı değildir, bu sayede deterministik birim testleri ve platformlar arası yeniden kullanım kolaylaşır.

## Kullanım örnekleri

`moon.pkg` dosyasına dahil edin:

```moonbit
import {
  "anydb/api/lb",
}
```

Üstel geri çekilme ve düzgün ağırlıklı döngüsel sorgulama zamanlayıcılarını yapılandırın:

```moonbit
// attempt. yeniden bağlanma denemesi için gecikmeyi hesaplar; üst sınıra tabidir ve sarsıntı stratejisi uygulanır
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Ağırlıklara göre düzgün ağırlıklı döngüsel sorgulama zamanlayıcısı oluşturur
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Aday düğüm diliminin hata devri sırasını yerinde hesaplar
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algoritmalar ve özellikler

- `Swrr`, tüm düğüm ağırlıkları eşit olduğunda sabit zamanlı imleçli döngüsel sorgulama hızlı yolunu kullanır; ağırlıklar eşit olmadığında düzgün dağılımı koruyarak yüksek ağırlıklı düğümlerin art arda yoğunlaşmasını önler
- `Swrr::order_subset`, `uniform_shuffle` ve `weighted_shuffle` fonksiyonlarının tümü, alt indeks aralıklarına dayalı yerinde yeniden sıralamayı destekler; ek dilim tahsisi gerektirmez
- `Backoff::delay_ms`, bit düzeyinde işlemlerle üst sınırı keser ve `Int64` aritmetiğiyle kaydırma taşmasını önler; `None`, `Full` ve `Equal` sarsıntı modlarını destekler

## Arayüz açıklaması

### Kesilmiş üstel geri çekilme

- `Jitter`: Sarsıntı modu enum'ı (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: Yapılandırma oluşturur ve geri çekilme milisaniyesini hesaplar

### Düzgün ağırlıklı döngüsel sorgulama ve karıştırma

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: Zamanlayıcı durumunu oluşturur ve sıfırlar
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: Bir sonraki düğümü seçer veya aday dilim için öncelik sırasını belirler
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: Geriye koymadan eşit ağırlıklı ve ağırlıklı karıştırma yapar

### Hata türleri

- `LbError`: `InvalidBackoff` ve `InvalidWeights` hatalarını içerir; `message()` metodu sunar

Kaynak kodu ve testler için [lb](https://github.com/anydb-run/api/tree/main/lb) adresine bakın.
