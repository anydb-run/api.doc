Na základe Apple M2 Max (ARM64 / ARMv8 NEON) a AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2) porovnanie priepustnosti `@blake3` a oficiálneho Rust `blake3` ako aj [b3_tree](https://github.com/u220/b3_tree) pri spojitom vstupe, rozdelení do blokovaných podstromov (`hash_blocks`) a slučovaní rodičovských uzlov (`merge_root`):

![Porovnanie priepustnosti MoonBit blake3, Rust blake3 a b3_tree](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Krátke správy (od `hash_64b` po `hash_1k`): priame komprimovanie cez skalárnu registrovú cestu v jednom bloku, čím sa obchádza oneskorenie plánovania a načítania SIMD
- Viac blokov a veľké správy (od `hash_16k` po `hash_4m`): natívny cieľ počas behu podľa vlastností procesora rozdeľuje jadrá na paralelnú komprimáciu viacerých blokov pre ARMv8 NEON alebo x86 AVX2 / AVX-512
- `hash_blocks_4m` a `merge_root`: vyhodnotenie priepustnosti pri rozdelení Merkleovho podstromu na bloky pevnej veľkosti a inkrementálnom slučovaní koreňových digestov; výstup zostáva bajtovo konzistentný so špecifikáciou `b3_tree`
- Cieľ Wasm-GC beží cez skalárnu registrovú cestu, pričom spája portabilitu naprieč platformami s konzistentnosťou výstupu
