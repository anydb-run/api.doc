Apple M2 Max (ARM64 / ARMv8 NEON) va AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2) asosida `@blake3`, rasmiy Rust `blake3` hamda [b3_tree](https://github.com/u220/b3_tree) o'rtasida uzluksiz kirish, bo'laklangan daraxtchalar (`hash_blocks`) va ota tugunlarni birlashtirish (`merge_root`) holatlaridagi o'tkazish qobiliyatini taqqoslash:

![MoonBit blake3, Rust blake3 va b3_tree o'tkazish qobiliyati taqqoslashi](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Qisqa xabarlar (`hash_64b` dan `hash_1k` gacha): bitta bo'lakli skalyar register yo'li bevosita siqiladi, bu esa ishga tushirish va SIMD yuklash kechikishlarini bartaraf etadi
- Ko'p bo'laklar va katta xabarlar (`hash_16k` dan `hash_4m` gacha): Native nishon ish vaqtida protsessor xususiyatlariga qarab ARMv8 NEON yoki x86 AVX2 / AVX-512 ko'p bo'lakli parallelni siqish yadrolarini taqsimlaydi
- `hash_blocks_4m` va `merge_root`: Merkle daraxtchalarini belgilangan hajmda bo'lish hamda ildiz xulosasini bosqichma-bosqich birlashtirish o'tkazish qobiliyati baholanadi; chiqish `b3_tree` spetsifikatsiyasi bilan baytma-bayt mos bo'lib qoladi
- Wasm-GC nishonida skalyar register yo'li ishlatiladi, bu esa platformalararo ko'chiriluvchanlik va chiqish mosligini ta'minlaydi
