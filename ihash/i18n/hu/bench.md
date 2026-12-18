Az Apple M2 Max (ARM64 / ARMv8 Crypto) és az AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI) platformokon összehasonlítva a `@ihash`, a Rust [ihash](https://github.com/u220/ihash), valamint a MoonBit beépített `@builtin.Hasher` könyvtár teljesítménye különböző méretű üzenetek és CTR-kulcsfolyam-kitöltés mellett:

![A MoonBit ihash, a Rust ihash és a beépített könyvtár teljesítményének összehasonlítása](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Rövid üzenetek tartománya (`hash_16b`–`hash_256b`): elsősorban a hívási konvenciók, a veremkeret előkészítése és az egy AES-összefűzés rögzített költségét mérjük
- Közepes és nagy üzenetek tartománya (`hash_1k`–`hash_1m`): a natív célok többcsatornás hardverutasítás-pipelines párhuzamos összefűzéssel dolgozzák fel a bemeneti blokkokat, kihasználva a memória-hozzáférési és dekódási sávszélesség felső határát
- `stream_1m`: a `Stream::fill` azon képességének értékelése, hogy hardverutasításokkal tömegesen generálja az AES-CTR kulcsfolyamot, és milyen kimeneti teljesítményt ér el
- A Wasm-GC célplatformon nullahalmaz-allokációt használó T-Table AES-megvalósítás fut, amely biztosítja, hogy bitenként megegyezzen a natív és a Rust referenciaimplementációval
