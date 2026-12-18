Apple M2 Max (ARM64 / ARMv8 Crypto) va AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI) asosida `@ihash`, Rust [ihash](https://github.com/u220/ihash) hamda MoonBit standart kutubxonasidagi `@builtin.Hasher` o‘rtasida turli o‘lchamdagi xabarlar va CTR kalit oqimi to‘ldirish sharoitidagi o‘tkazish qobiliyatini taqqoslash:

![MoonBit ihash, Rust ihash va standart kutubxona o‘tkazish qobiliyati taqqoslashi](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Qisqa xabarlar oralig‘i (`hash_16b` dan `hash_256b` gacha): asosan chaqiruv konvensiyasi, yuguruk ramkasini tayyorlash va bitta AES aylanmasidagi doimiy xarajatlar o‘lchanadi
- O‘rtacha va katta xabarlar oralig‘i (`hash_1k` dan `hash_1m` gacha): Native maqsad ko‘p kanalli apparat instruktsiyalari oqimi orqali kirish bloklarini parallel aylash orqali xotiraga kirish va kodni dekodlash kengligining yuqori chegarasidan foydalanadi
- `stream_1m`: `Stream::fill` orqali apparat instruktsiyalari yordamida AES-CTR kalit oqimini to‘plab yaratishdagi chiqish o‘tkazish qobiliyati baholanadi
- Wasm-GC maqsadida yig‘ma ajratmasiz T-Table AES implementatsiyasi ishlatiladi, bu Native va Rust referans implementatsiyalari bilan bitma-bit moslikni ta’minlaydi
