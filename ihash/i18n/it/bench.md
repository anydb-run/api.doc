Basandosi su Apple M2 Max (ARM64 / ARMv8 Crypto) e AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI), si confronta il throughput di `@ihash`, di Rust [ihash](https://github.com/u220/ihash) e di `@builtin.Hasher` della libreria standard di MoonBit su messaggi di diverse dimensioni e con riempimento del flusso di chiavi CTR:

![Confronto del throughput tra ihash di MoonBit, ihash di Rust e la libreria standard](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Intervallo di messaggi brevi (da `hash_16b` a `hash_256b`): si misura principalmente l'overhead fisso della convenzione di chiamata, della preparazione dello stack frame e della compressione AES in un singolo giro
- Intervallo di messaggi medio-grandi (da `hash_1k` a `hash_1m`): il target Native comprime in parallelo i blocchi di input tramite pipeline di istruzioni hardware multicanale, sfruttando al massimo la larghezza di banda di accesso alla memoria e di decodifica
- `stream_1m`: si valuta il throughput in uscita di `Stream::fill` per la generazione in batch del flusso di chiavi AES-CTR tramite istruzioni hardware
- Il target Wasm-GC esegue un'implementazione AES a T-Table senza allocazioni in heap, garantendo la coerenza bit a bit con le implementazioni di riferimento Native e Rust
