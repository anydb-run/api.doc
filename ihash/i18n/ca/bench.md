Basat en Apple M2 Max (ARM64 / ARMv8 Crypto) i AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI), es compara el rendiment de `@ihash`, Rust [ihash](https://github.com/u220/ihash) i `@builtin.Hasher` de la biblioteca estàndard de MoonBit en missatges de diverses mides amb ompliment de flux de clau CTR:

![Comparativa del rendiment de ihash de MoonBit, ihash de Rust i la biblioteca estàndard](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Interval de missatges curts (de `hash_16b` a `hash_256b`): es mesura principalment la càrrega fixa associada a la convenció de crida, la preparació del marc d'apilament i la compressió en una sola ronda d'AES
- Interval de missatges mitjans i grans (de `hash_1k` a `hash_1m`): l'objectiu Native paral·lela la compressió de blocs d'entrada mitjançant pipelines d'instruccions de maquinari multicanal, aprofitant al màxim l'amplada de banda d'accés a memòria i de descodificació
- `stream_1m`: s'avalua el rendiment de sortida de `Stream::fill` en generar en lots el flux de clau AES-CTR mitjançant instruccions de maquinari
- L'objectiu Wasm-GC executa una implementació AES amb T-Table sense cap assignació de pila, garantint coherència a nivell de bit amb les implementacions de referència Native i Rust
