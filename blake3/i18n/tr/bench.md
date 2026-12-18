Apple M2 Max (ARM64 / ARMv8 NEON) ve AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2) tabanlı olarak `@blake3`, resmi Rust `blake3` ve [b3_tree](https://github.com/u220/b3_tree) arasında sürekli girdi, parçalı alt ağaç (`hash_blocks`) ve üst düğüm birleştirme (`merge_root`) senaryolarında işleme verimliliği karşılaştırması:

![MoonBit blake3 ile Rust blake3 ve b3_tree işleme verimliliği karşılaştırması](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Kısa mesajlar (`hash_64b` ila `hash_1k`): Tek parçalı skaler yazmacı yolu doğrudan sıkıştırma gerçekleştirir, komut planlama ve SIMD yükleme gecikmelerini ortadan kaldırır
- Çoklu parçalar ve büyük mesajlar (`hash_16k` ila `hash_4m`): Native hedef, çalışma zamanında işlemci özelliklerine göre ARMv8 NEON veya x86 AVX2 / AVX-512 çoklu parçalı paralel sıkıştırma çekirdeklerini dağıtır
- `hash_blocks_4m` ve `merge_root`: Sabit boyutlu Merkle alt ağaçları oluşturma ve artımlı kök özet birleştirmenin işleme verimliliğini değerlendirir; çıktı, `b3_tree` spesifikasyonuyla bayt düzeyinde tutarlı kalır
- Wasm-GC hedefi, skaler yazmacı yolunu çalıştırarak platformlar arası taşınabilirlik ile çıktı tutarlılığını bir arada sağlar
