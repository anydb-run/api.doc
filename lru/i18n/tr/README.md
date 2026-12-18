# lru

Tamamen MoonBit ile uygulanmış, hem Native hem de Wasm-GC hedeflerini destekleyen yüksek performanslı bir genel LRU önbellek kütüphanesi.

Statik dizin dizisi ile çift yönlü bağlı listenin indislerini ve boş konum geri dönüşüm listesini bir araya getiren bir tasarım kullanır; ısınma sürecinden sonra okuma, yazma ve eleme işlemleri, düğüm nesnelerinin sık sık tahsis edilmesi olmaksızın amortize edilmiş sabit zamanda tamamlanır. Öğelerin eleme, silme veya küçültme işlemlerinde, GC'nin zamanında geri dönüşüm yapabilmesi için anahtar-değer referansları otomatik olarak temizlenir.

## Kullanım Örneği

`moon.pkg` içine dahil edin:

```moonbit
import {
  "anydb/api/lru",
}
```

Sabit kapasiteli bir önbellek oluşturun, isabet oranını artırın ve eleme için konumları önceden ayırın:

```moonbit
// Kapasite sınırı olan bir önbellek oluşturun ve anahtar-değer çiftleri yazın
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Isabetli okumalar, öğeyi en son kullanılan uca taşır; `peek` ise mevcut sırayı korur
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Yeni bir öğe yazmadan önce, en uzun süredir kullanılmayan öğeyi önceden eleme yaparak harici temizleme maliyetini birleştirebilirsiniz
let pre_evict = cache.evict_if_full()
```

## Tasarım ve Performans

- Alt katman, çift yönlü bağlı listeyi yönetmek için yığın işaretçileri yerine tamsayı indisler kullanır; bu da GC tarama yükünü azaltır ve önbellek yerelliğini artırır.
- Boş konum listesi ve `Map[K, Int]` dizini ile birlikte `get`, `put` ve `remove` işlemlerinin tümü sabit zaman karmaşıklığına sahiptir.
- `evict_if_full()` ve `pop_lru()` yöntemleri sunar; bu sayede üst katmanlar (örneğin PostgreSQL ön derlenmiş ifade önbelleği), eleme gerçekleştiğinde kapatılan ifade mesajlarını aynı ağ gidiş-dönüşünde birleştirebilir.
- Çalışma zamanında kapasitenin dinamik olarak ayarlanmasını (`resize`) ve sıfır kapasiteyle devre dışı bırakma modunu destekler.

## Arayüz Açıklamaları

### Oluşturma ve Kapasite Sorgulama

- `Lru(capacity)`: Maksimum öğe sayısına göre bir önbellek oluşturur; pozitif olmayan kapasiteler önbellek davranışını otomatik olarak devre dışı bırakır.
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: Kapasiteyi sorgular veya dinamik olarak küçültür; sınır aşıldığında LRU sırasına göre eleme yapılan öğelerin listesini döndürür.

### Okuma, Yazma ve Eleme İşlemleri

- `get(key)` / `peek(key)` / `contains(key)`: Öğeyi arar; yalnızca `get` en son kullanılan sırasını günceller.
- `peek_mru()` / `peek_lru()`: Sırayı değiştirmeden baştaki ve sondaki öğeleri görüntüler.
- `iter()`: Anahtar-değer çiftlerini en son kullanılanlardan en uzun süredir kullanılmayanlara doğru sıralayarak döngüye alır.
- `put(key, val)` / `get_or_insert(key, init)`: Yazma veya geciktirilmiş başlatma yapar; kapasite dolu olduğunda eleme yapılan eski anahtar-değer çiftini döndürür.
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: Tam olarak eleme yapar, tek bir öğeyi siler veya dahili depolamayı sıfırlar.

Kaynak kodu ve testler için [lru](https://atomgit.com/anydb/api/tree/main/lru) adresine bakın.
