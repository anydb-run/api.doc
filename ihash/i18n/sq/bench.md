Bazuar në Apple M2 Max (ARM64 / ARMv8 Crypto) dhe AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI), krahasimi i përftueshmërisë së `@ihash`, Rust [ihash](https://github.com/u220/ihash) dhe `@builtin.Hasher` të bibliotekës standarde MoonBit për mesazhe me madhësi të ndryshme dhe mbushje me rrjedhë çelëshi CTR:

![Krahasimi i përftueshmërisë së ihash të MoonBit me ihash të Rust-it dhe bibliotekën standarde](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Hapësira e mesazheve të shkurtra (nga `hash_16b` deri në `hash_256b`): vlerësimi kryesor i barrës fikse të protokollit të thirrjeve, përgatitjes së kuadrit të grumbullit dhe palosjes së vetme AES
- Hapësira e mesazheve të mesme dhe të mëdha (nga `hash_1k` deri në `hash_1m`): objektivi Native përdor paralelizimin e palosjes së blloqeve hyrëse përmes pipeline-ve të instrukcioneve harduerike me shumë kanale, duke shfrytëzuar kufirin e sipërm të brezit të aksesit në memorie dhe të dekodimit
- `stream_1m`: vlerësimi i përftueshmërisë së daljes së `Stream::fill` gjatë gjenerimit në grupe të rrjedhës së çelëshit AES-CTR me instrukcione harduerike
- Objektivi Wasm-GC ekzekuton një implementim AES me T-Table pa alokim në grumbull, duke garantuar përputhje bit pas biti me implementimet referuese Native dhe Rust
