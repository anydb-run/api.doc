Salīdzinot `@ihash`, Rust [ihash](https://github.com/u220/ihash) un MoonBit standarta bibliotēkas `@builtin.Hasher` caurlaidi dažāda izmēra ziņojumiem un CTR atslēgu plūsmas aizpildīšanai, balstoties uz Apple M2 Max (ARM64 / ARMv8 Crypto) un AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI):

![MoonBit ihash, Rust ihash un standarta bibliotēkas caurlaides salīdzinājums](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Īso ziņojumu diapazons (`hash_16b` līdz `hash_256b`): galvenokārt tiek novērtēts izsaukuma līguma, steka rāmja sagatavošanas un viena AES saraušanas cikla fiksētais izdevums
- Vidējo un lielo ziņojumu diapazons (`hash_1k` līdz `hash_1m`): Native mērķis, izmantojot vairāku kanālu aparatūras instrukciju cauruļvadu, paralēli sarko ieejas blokus, pilnībā izmantojot atmiņas piekļuves un dekodēšanas joslas platumu
- `stream_1m`: tiek novērtēta `Stream::fill` AES-CTR atslēgu plūsmas izvades caurlaide, ģenerējot to masveidā ar aparatūras instrukcijām
- Wasm-GC mērķī tiek izpildīta T-Table AES implementācija bez kaudzes piesaistes, garantējot bitu precīzu atbilstību Native un Rust etalona implementācijām
