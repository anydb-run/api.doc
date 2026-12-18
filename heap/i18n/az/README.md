# heap

Tamamilə MoonBit dilində həyata keçirilmiş universal ikili minimal yığın və indekslənə bilən minimal yığın kitabxanası; heç bir xarici asılılığı yoxdur və Native, Wasm-GC, Wasm, eləcə də JS hədəflərini dəstəkləyir.

`MinHeap` yüngül prioritet növbəsi və xətti zamanda Floyd yığınqurma alqoritmi təqdim edir; `IndexedHeap` isə nəsillər və dövr yoxlamaları ilə təchiz olunmuş `Handle` vasitəsilə istənilən elementin loqarifmik zamanda silinməsini və prioritetinin yenilənməsini dəstəkləyir. Bu, asinxron zamanlayıcı cədvəlləşdirməsi və əlaqələrin aktiv deyillik müddəti bitdikdə aradan qaldırılması üçün uyğundur.

## İstifadə nümunələri

`moon.pkg` faylında əlavə edin:

```moonbit
import {
  "anydb/api/heap",
}
```

Adi minimal yığından və dinamik olaraq silinə və dəyişdirilə bilən indekslənə bilən minimal yığından istifadə:

```moonbit
// Xətti zamanda yerində yığın qurub ən kiçik elementi çıxarın
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// İstənilən vaxt ləğv edilə və ya prioriteti dəyişdirilə bilən tapşırıq tutacaqlarını idarə etmək üçün IndexedHeap-dən istifadə edin
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Dizayn və xüsusiyyətlər

- Aşağıya və yuxarıya filtrasiyada boşluq köçürməsi tətbiq olunur ki, hər bir mübadilə zamanı massivə yazılan dəyişikliklərin sayı azalsın.
- `IndexedHeap` daxili yaddaşdan istifadə etmək üçün boş yuvalar yığınından faydalanır və element silinən kimi istinadları təmizləyərək GC tərəfindən geri alınmasını təmin edir.
- `Handle` yuvanın nəsli və sıfırlanma dövrü məlumatlarını daşıyır ki, artıq silinmiş və ya təmizlənmiş tutacaqların yeni yazılmış elementlər üzərində səhv əməliyyat etməsinin qarşısı alınsın.

## Arayüz izahı

### Universal minimal yığın

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: `Compare` və ya fərdi müqayisə funksiyası əsasında boş yığın yaradır.
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: xətti zamanda yığın qurur.
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: yığına əlavəetmə, yığından çıxarma və yığının zirvəsini tək dəfəlik aşağı filtrasiya ilə əvəz etmə əməliyyatlarıdır.

### İndekslənə bilən minimal yığın

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: indekslənə bilən minimal yığın yaradır.
- `push(val)`: elementi daxil edir və elementin yerini müəyyənləşdirmək üçün istifadə oluna bilən qeyri-şəffaf `Handle` qaytarır.
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: ən kiçik elementi sorğulayır və ya çıxarır.
- `remove(handle)` / `update(handle, val)`: tutacaq əsasında düyünü loqarifmik zamanda silir, yeniləyir və yığın sırasını yenidən qurur; tutacaq etibarsızlaşdıqda `None` qaytarır.
- `length()` / `is_empty()` / `clear()`: element sayını sorğulayır, yığını təmizləyir və sıfırlayır (köhnə tutacaqları etibarsızlaşdırır).

Mənbə kodu və testlər [heap](https://github.com/anydb-run/api/tree/main/heap) ünvanında yerləşir.
