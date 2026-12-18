# http/bench/tcp

HTTP/1.1 dövrü TCP serverlərinin ötürmə qabiliyyəti müqayisə etalonu: eyni yerli dövrü bağlantıda paralel yük sınağı şəraitində özümüzün hazırladığı [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) serveri ilə rəsmi `moonbitlang/core/async/http` serverinin performansını müqayisə edir.

Yaddaş səviyyəli mikroetalon üçün [http/bench](https://github.com/anydb-run/api/tree/main/http/bench) bölməsinə baxın.

## İşəsalma qaydası

Bu etalon yalnız Native hədəfini dəstəkləyir; birbaşa işlədilə və ya ümumiləşdirici skript vasitəsilə ötürmə qabiliyyəti müqayisəsi çıxışı əldə edilə bilər:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Qiymətləndirmə layihələri

- `tcp_get_c1_300`: bir davamlı bağlantı vasitəsilə ardıcıl `GET /health` sorğuları
- `tcp_get_c16_1600`: çoxkanallı paralel davamlı bağlantılar vasitəsilə `GET /health` sorğuları
- `tcp_put128_c16_1600`: çoxkanallı paralel davamlı bağlantılar vasitəsilə 128 baytlıq yük daşıyan `PUT /echo` əks-səda sorğuları
