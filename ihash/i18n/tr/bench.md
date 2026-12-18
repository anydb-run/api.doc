Apple M2 Max (ARM64 / ARMv8 Crypto) ve AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI) tabanlı olarak, `@ihash` ile Rust [ihash](https://github.com/u220/ihash) ve MoonBit standart kütüphanesi `@builtin.Hasher` arasında farklı boyutlardaki mesajlarda ve CTR anahtar akışı dolgusundaki geçiş kapasitesi karşılaştırması:

![MoonBit ihash, Rust ihash ve standart kütüphane geçiş kapasitesi karşılaştırması](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Kısa mesaj aralığı (`hash_16b` ila `hash_256b`): Çağrı sözleşmesi, yığın çerçevesi hazırlığı ve tek tur AES katlamasının sabit maliyetleri ağırlıklı olarak ölçülür
- Orta-ili büyük mesaj aralığı (`hash_1k` ila `hash_1m`): Native hedef, çok kanallı donanım komutu boru hatları aracılığıyla girdi bloklarını paralel katlayarak bellek erişimi ve kod çözme bant genişliğinin üst sınırını kullanır
- `stream_1m`: `Stream::fill`'in donanım komutları aracılığıyla toplu AES-CTR anahtar akışı üretirkenki çıktı geçiş kapasitesi değerlendirilir
- Wasm-GC hedefi, sıfır yığın tahsisli T-Table AES uygulamasını çalıştırarak Native ve Rust referans uygulamalarıyla bit düzeyinde tutarlılığı garanti eder
