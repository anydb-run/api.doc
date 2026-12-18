Apple M2 Max (ARM64 / ARMv8 Crypto) ja AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI) põhjal võrreldakse `@ihash`-i, Rusti [ihash](https://github.com/u220/ihash) ning MoonBiti standardraamatukogu `@builtin.Hasher` läbilaskevõimet erineva suurusega sõnumite ja CTR-võtmevoo täitmise korral:

![MoonBiti ihashi, Rusti ihashi ja standardraamatukogu läbilaskevõime võrdlus](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Lühisõnumite vahemik (`hash_16b` kuni `hash_256b`): keskendutakse kutsekonventsiooni, virnaframe ettevalmistamise ja ühevoorulise AESi kokkutõmbamise fikseeritud kulu mõõtmisele
- Keskmise ja suure suurusega sõnumite vahemik (`hash_1k` kuni `hash_1m`): Native sihtmärk kasutab mitmakanalilist riistvaraliste juhiste töötoru, et teha sisendblokkide parallelset kokkutõmbamist, maksimeerides mälujuurdepääsu ja dekodeerimise ribalaiuse
- `stream_1m`: hinnatakse `Stream::fill` väljundläbilaskevõimet AES-CTR-võtmevoogude partii kaupa genereerimisel riistvaraliste juhiste abil
- Wasm-GC sihtmärk käivitab null heap-jaotuseta T-Table AESi rakenduse, tagades bititasemelise vastavuse Native'i ja Rusti võrdlusrakendustega
