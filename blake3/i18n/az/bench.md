Apple M2 Max (ARM64 / ARMv8 NEON) və AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2) əsasında `@blake3`-ün rəsmi Rust `blake3` və [b3_tree](https://github.com/u220/b3_tree)-lə ardıcıl giriş, parçalı alt ağac (`hash_blocks`) və ana düyünün birləşdirilməsi (`merge_root`) hallarında məhsuldarlıq müqayisəsi:

![MoonBit blake3, Rust blake3 və b3_tree məhsuldarlıqlarının müqayisəsi](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Qısa mesajlar (`hash_64b`-dən `hash_1k`-ədək): tək bloklu skalyar qeyd yolu birbaşa sıxılır, cədvəlləşdirmə və SIMD yükləmə gecikmələrindən yayın
- Çoxlu blok və böyük mesajlar (`hash_16k`-dan `hash_4m`-ədək): Native hədəf iş vaxtında prosessor xüsusiyyətlərinə uyğun ARMv8 NEON və ya x86 AVX2 / AVX-512 çoxbloklu paralel sıxma nüvələrini seçir
- `hash_blocks_4m` və `merge_root`: sabit ölçüyə görə Merkle alt ağaclarının bölünməsi və kök xülasələrinin artımlı birləşdirilməsi məhsuldarlığının qiymətləndirilməsi; çıxış `b3_tree` spesifikasiyası ilə bayt səviyyəsində uyğun qalır
- Wasm-GC hədəfi platformalararası portativlik və çıxış uyğunluğunu təmin etmək üçün skalyar qeyd yolunu işlədir
