# bench

Alt paketlər arasında paylaşılabilən performans mikrobenchmark köməkçi kitabxanası; adaptiv median vaxtlayıcı, determinativ test məlumatları qurucusu və JSON metrik formatlaşdırma alətləri təqdim edir, həmçinin Native, Wasm, Wasm-GC və JS hədəflərini dəstəkləyir.

## İstifadə nümunəsi

`moon.pkg` faylına daxil edin:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Adaptiv median vaxtlayıcıdan sinxron və asinxron nüvə əməliyyatlarının vaxtını ölçmək və vahid strukturlu metrikalar çıxarmaq üçün istifadə edin:

```moonbit
// Determinativ giriş dilimini hazırlayın və adaptiv mikrobenchmark vaxtlayıcısını işə salın
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Bayt ötürmə sürəti formatında JSON metrikalarını çıxarın
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Arayüz izahı

### Adaptiv median vaxtlama

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: bir dəfəlik qızdırma və ya vaxt büdcəsi vasitəsilə iterasiya sayını kalibrləyir və `(median_us, xor_sink)` qaytarır
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: asinxron iş yükünün hər turundakı median mikrosekund vaxtını ölçür

### Determinativ məlumatlar və JSON metrikaları

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: müxtəlif benchmark testləri arasında təkrarlanabilən saxta təsadüfi bayt ardıcıllıqları yaradır
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: standart benchmark nəticələri üçün JSON obyektləri yaradır

Mənbə kodu və testlər [bench](https://atomgit.com/anydb/api/tree/main/bench) bölməsindədir.
