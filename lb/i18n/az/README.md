# lb

Tamamilə MoonBit-də həyata keçirilmiş yük balanslaşdırma və eksponensial geri çəkilmə alqoritmləri kitabxanası, sıfır xarici asılılıq, eyni zamanda Native, Wasm-GC, Wasm və JS hədəflərini dəstəkləyir.

Hamar çəkili dövrü seçim, eyni ehtimallı və çəkili təsadüfi qarışdırma, eləcə də sarsıntılı kəsilmiş eksponensial geri çəkilmə alqoritmləri ayrıca ayrılır, sistem saatına və ya təsadüfi mənbəyə bağlanmır, beləliklə deterministik vahid testlər və platformalararası təkrar istifadə asanlaşır.

## İstifadə nümunəsi

`moon.pkg` faylında daxiletin:

```moonbit
import {
  "anydb/api/lb",
}
```

Eksponensial geri çəkilmə və hamar çəkili dövrü seçim planlaşdırıcısını konfiqurasiya edin:

```moonbit
// attempt-ci yenidən qoşulma gecikməsini hesablayın, yuxarı həddə məhdudlaşdırılır və sarsıntı strategiyası tətbiq olunur
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Çəkilərə uyğun hamar çəkili dövrü seçim planlaşdırıcısı yaradın
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Namizəd düyün diliminin nasazlıq keçid ardıcıllığını yerində hesablayın
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Alqoritmlər və xüsusiyyətlər

- `Swrr` bütün düyünlərin çəkiləri eyni olduqda sabit vaxtla kursorlu dövrü seçim sürətli yolundan keçir; çəkilər fərqli olduqda isə hamar paylanmanı qoruyaraq yüksək çəkili düyünlərin ardıcıl partlayışının qarşısını alır.
- `Swrr::order_subset`, `uniform_shuffle` və `weighted_shuffle` hamısı alt indekslər intervalına əsasən yerində yenidən sıralanmanı dəstəkləyir, sıfır əlavə dilim ayrılması tələb olunmur.
- `Backoff::delay_ms` bit əməliyyatları ilə yuxarı həddi kəsir və `Int64` aritmetikasından istifadə edərək sürüşdürmə daşmasının qarşısını alır, `None`, `Full` və `Equal` sarsıntı rejimlərini dəstəkləyir.

## Arayüz izahı

### Kəsilmiş eksponensial geri çəkilmə

- `Jitter`: sarsıntı rejimi enumu (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: konfiqurasiya yaradır və geri çəkilmə müddətini millisaniyə ilə hesablayır.

### Hamar çəkili dövrü seçim və qarışdırma

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: planlaşdırma vəziyyətini yaradır və sıfırlayır.
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: növbəti düyünü seçir və ya namizəd dilim üçün prioritet ardıcıllığı müəyyənləşdirir.
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: qaytarılmadan eyni çəkili və çəkili qarışdırma.

### Səhv növləri

- `LbError`: `InvalidBackoff` və `InvalidWeights` növlərini ehtiva edir; `message()` metodu təqdim olunur.

Mənbə kodu və testlər [lb](https://github.com/anydb-run/api/tree/main/lb) ünvanında yerləşir.
