Apple M2 Max (ARM64 / ARMv8 Crypto) və AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI) əsasında `@ihash` ilə Rust [ihash](https://github.com/u220/ihash) və MoonBit standart kitabxanasının `@builtin.Hasher` arasında müxtəlif ölçülü mesajlar və CTR açar axını doldurulması şəraitində məhsuldarlıq müqayisəsi:

![MoonBit ihash, Rust ihash və standart kitabxananın məhsuldarlıq müqayisəsi](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Qısa mesaj diapazonu (`hash_16b`-dən `hash_256b`-dək): əsasən çağırış konvensiyası, yığın çərçivəsinin hazırlanması və bir dövrəli AES yığılmasının sabit xərci ölçülür
- Orta və böyük mesaj diapazonu (`hash_1k`-dən `hash_1m`-dək): Native hədəfi çoxkanallı aparat təlimatları boru xətti vasitəsilə giriş bloklarını paralel yığıb yaddaşa çıxış və kodu açma ötürmə qabiliyyətinin maksimum həddindən istifadə edir
- `stream_1m`: `Stream::fill` funksiyasının aparat təlimatları vasitəsilə AES-CTR açar axınını toplu şəkildə yaradarkən çıxış məhsuldarlığının qiymətləndirilməsi
- Wasm-GC hədəfi heç bir yığın ayırmadan T-Table AES reallaşdırmasını işlədir və Native ilə Rust istinad reallaşdırmaları ilə bit səviyyəsində uyğunluğu təmin edir
