# http/bench/tcp

HTTP/1.1 lokal halqa TCP serverining oʻtkazuvchanlikni taqqoslash etaloni: bir xil mahalliy lokal halqa rejimida parallel yuklama sinovlari ostida mustaqil ishlab chiqilgan [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) va rasmiy `moonbitlang/core/async/http` serveri unumdorligi taqqoslanadi.

Xotira darajasidagi mikro-etalonlar uchun [http/bench](https://github.com/anydb-run/api/tree/main/http/bench) qismiga qarang.

## Ishga tushirish usuli

Ushbu etalon faqat Native nishonini qoʻllab-quvvatlaydi; uni toʻgʻridan-toʻgʻri ishga tushirish yoki umumlashtirish skripti orqali oʻtkazuvchanlik taqqoslash natijalarini chiqarish mumkin:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Baholash loyihalari

- `tcp_get_c1_300`: bitta uzoq davom etuvchi ulanish orqali `GET /health` soʻrovlarni uzluksiz yuborish
- `tcp_get_c16_1600`: koʻp kanalli parallel uzoq davom etuvchi ulanishlar orqali `GET /health` soʻrovlarni yuborish
- `tcp_put128_c16_1600`: koʻp kanalli parallel uzoq davom etuvchi ulanishlar orqali 128 baytlik yuk tashuvchiga ega `PUT /echo` aks ettirish soʻrovlarni yuborish
