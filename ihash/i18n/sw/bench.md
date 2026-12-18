Kwa kutumia Apple M2 Max (ARM64 / ARMv8 Crypto) na AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI), kulinganisha `@ihash` na Rust [ihash](https://github.com/u220/ihash) pamoja na `@builtin.Hasher` ya maktaba ya kawaida ya MoonBit kwa upitishaji wa data chini ya ujumbe wa ukubwa tofauti na kujazwa kwa mtiririko wa ufunguo wa CTR:

![Ulinganisho wa upitishaji wa data kati ya MoonBit ihash, Rust ihash na maktaba ya kawaida](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Masafa ya ujumbe mafupi (`hash_16b` hadi `hash_256b`): kufikiri hasa gharama thabiti za mikataba ya kuita, maandalizi ya fremu ya staki, na kupindua kwa mzunguko mmoja wa AES
- Masafa ya ujumbe wa kati na makuu (`hash_1k` hadi `hash_1m`): lengo la Native linapindua vizuizi vya ingizo kwa mfululizo wa maagizo ya vifaa wenye njia kadhaa kwa usawa, likitumia kikamilifu uasi wa upakuaji data na upakuaji maagizo
- `stream_1m`: kuthamini upitishaji wa data wa `Stream::fill` unapozalisha kwa wingi mtiririko wa ufunguo wa AES-CTR kwa kutumia maagizo ya vifaa
- Lengo la Wasm-GC hutekeleza AES ya T-Table isiyo na ugawaji wa heap, huku likihakikisha uthabiti wa biti na utekelezaji wa marejeo wa Native na Rust
