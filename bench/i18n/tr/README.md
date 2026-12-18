# bench

Alt paketler arasında paylaşılan performans mikro-benchmark yardımcı kütüphanesi; uyarlanabilir medyan süre sayacı, deterministik test verisi oluşturucu ve JSON metrik biçimlendirme aracı sunar, Native, Wasm, Wasm-GC ve JS hedeflerini destekler.

## Kullanım Örneği

`moon.pkg` içine dışa aktarın:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Uyarlanabilir medyan süre sayacı ile senkron ve asenkron çekirdek sürelerini ölçün ve birleşik yapılandırılmış metrikleri dışa aktarın:

```moonbit
// Deterministik giriş dilimlerini hazırla ve uyarlanabilir mikro-benchmark zamanlamasını çalıştır
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// JSON metrikleri bayt geçiş hızı biçiminde dışa aktar
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Arayüz Açıklaması

### Uyarlanabilir Medyan Zamanlama

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: Tek ısınma turu veya zaman bütçesiyle yineleme sayısını kalibre eder ve `(median_us, xor_sink)` döndürür
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: Asenkron iş yüklerinin tur başına medyan mikrosaniye sürelerini ölçer

### Deterministik Veri ve JSON Metrikleri

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: Benchmark'ler arasında tekrarlanabilen sözde-rastgele bayt dizileri üretir
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: Standart benchmark sonuç JSON nesnelerini oluşturur

Kaynak kod ve testler için [bench](https://atomgit.com/anydb/api/tree/main/bench) bölümüne bakın.
