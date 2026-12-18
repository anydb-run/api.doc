# lru

Tamamilə MoonBit-də həyata keçirilmiş yüksək performanslı ümumi LRU keş kitabxanası; həm Native, həm də Wasm-GC hədəflərini dəstəkləyir.

Statik indeks massivini ikitərəfli siyahı indeksləri və boş yuvaların geri qaytarılması siyahısı ilə birləşdirən dizayn; ilkin hazırlıqdan sonra oxuma, yazma və elementin çıxarılması orta hesablama ilə sabit vaxtda tamamlanır və düyün obyektlərinin tez-tez ayrılması baş vermir; elementlər çıxarıldıqda, silindikdə və ya tutum azaldıldıqda açar–dəyər istinadları avtomatik təmizlənir ki, GC onları vaxtında geri qaytara bilsin.

## İstifadə nümunəsi

`moon.pkg` faylına daxil edin:

```moonbit
import {
  "anydb/api/lru",
}
```

Müəyyən tutumlu keş yaradın, uyğunluq hallarını artırın və çıxarılacaq yuvaları əvvəlcədən ayırın:

```moonbit
// Tutum limiti müəyyən edilmiş keş yaradın və açar–dəyər cütləri yazın
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Uğurlu oxuma elementi ən son istifadə olunan tərəfə keçirir, `peek` isə ardıcıllığı dəyişdirmir
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Yeni element yazmazdan əvvəl ən uzun müddət istifadə olunmamış elementi əvvəlcədən çıxararaq xarici təmizləmə xərclərini birləşdirmək olar
let pre_evict = cache.evict_if_full()
```

## Dizayn və performans

- Aşağı səviyyədə ikitərəfli siyahı yığın göstəriciləri əvəzinə tam ədəd indeksləri ilə idarə olunur; bu, GC-nin skanlama yükünü azaldır və keşin lokallığını artırır
- Boş yuvalar siyahısı `Map[K, Int]` indeksi ilə birlikdə işləyərək `get`, `put` və `remove` əməliyyatlarının hamısı üçün sabit vaxt mürəkkəbliyi təmin edir
- `evict_if_full()` və `pop_lru()` funksiyaları təqdim olunur; bunlar yuxarı səviyyənin (məsələn, PostgreSQL-in əvvəlcədən kompilyasiya olunmuş ifadə keşinin) element çıxarılanda bağlanmış ifadə mesajlarını eyni şəbəkə turuna birləşdirməsinə imkan verir
- Çalışma zamanı tutumun dinamik olaraq tənzimlənməsini (`resize`) və sıfır tutumlu deaktivasiya rejimini dəstəkləyir

## Arayüz izahı

### Qurulma və tutumun sorğulanması

- `Lru(capacity)`: Maksimum element sayına görə keş yaradır; müsbət olmayan tutum keş davranışını avtomatik deaktiv edir
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: Tutumu sorğulayır və ya dinamik olaraq azaldır; limit aşıldıqda LRU ardıcıllığı ilə çıxarılan elementlərin siyahısını qaytarır

### Oxuma, yazma və çıxarma əməliyyatları

- `get(key)` / `peek(key)` / `contains(key)`: Elementi axtarır; yalnız `get` ən son istifadə ardıcıllığını yeniləyir
- `peek_mru()` / `peek_lru()`: Ardıcıllığı dəyişdirmədən baş və axır elementlərə baxır
- `iter()`: Açar–dəyər cütlərini ən son istifadə olunan elementdən ən uzun müddət istifadə olunmamış elementə doğru gəzir
- `put(key, val)` / `get_or_insert(key, init)`: Elementi yazır və ya gecikdirilmiş ilkinləşdirmə aparır; tutum dolduqda çıxarılan köhnə açar–dəyər cütünü qaytarır
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: Dəqiq çıxarma, tək elementin silinməsi və ya daxili yaddaşın sıfırlanmasını həyata keçirir

Mənbə kodu və testlər [lru](https://atomgit.com/anydb/api/tree/main/lru) ünvanında mövcuddur.
