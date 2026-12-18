# captcha/bench

Axın işıq zərrəcikləri ilə klik seçmə doğrulama kodu yaradılması, zərrəcik renderi, WebP animasiya kodlaşdırılması və klik yoxlaması üzrə ucdan uca performans etalon dəsti.

Əsas kitabxana [captcha](https://github.com/anydb-run/api/tree/main/captcha) qovluğundadır; müqayisə göstəriciləri üçün əsas kitabxana sənədindəki performans qiymətləndirməsi bölməsinə baxın.

## İşə salma qaydası

Nativ və Wasm-GC ucdan uca etalon testlərini işə salın:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

MoonBit və Rust üzrə ucdan uca müqayisə etalon testlərini işə salın və nəticələri yaradın:

```bash
bun ./captcha/bench/script/run.js
```

Hot funksiyaları analiz etmək üçün nümunə götürmə və disassambley alətlərindən istifadə edin:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Qiymətləndirmə maddələri

- Tam yaradılma: üslub planlaşdırması, səma işığı interpolyasiyası, zərrəcik renderi və WebP animasiya kodlaşdırmasını əhatə edən ümumi icra müddəti
- Yalnız zərrəcik renderi: `targets` üslubu və hər kadrda zərrəciklərin və fonun sintezinə sərf olunan vaxtın ayrıca statistikası
- Yalnız hədəf çıxarılması: sırf BLAKE3 və WyRand koordinatlarının törədilməsinə sərf olunan vaxtın qiymətləndirilməsi
- Klik yoxlaması: yaddaş istehlakı və dairəvi sahəyə düşmə yoxlamasına sərf olunan vaxtın qiymətləndirilməsi
