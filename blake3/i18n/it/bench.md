Basandosi su Apple M2 Max (ARM64 / ARMv8 NEON) e AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2), si confronta il throughput di `@blake3`, della libreria Rust ufficiale `blake3` e di [b3_tree](https://github.com/u220/b3_tree) in scenari di input continuo, suddivisione in sottoalberi (`hash_blocks`) e fusione dei nodi genitore (`merge_root`):

![Confronto del throughput tra MoonBit blake3, Rust blake3 e b3_tree](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Messaggi brevi (da `hash_64b` a `hash_1k`): compressione diretta tramite il percorso a registri scalari in un singolo blocco, evitando ritardi di scheduling e di caricamento SIMD
- Blocchi multipli e messaggi di grandi dimensioni (da `hash_16k` a `hash_4m`): il target nativo distribuisce a runtime, in base alle caratteristiche del processore, i kernel di compressione parallela multi-blocco per ARMv8 NEON o x86 AVX2 / AVX-512
- `hash_blocks_4m` e `merge_root`: valutazione del throughput derivante dalla suddivisione degli alberi di Merkle in blocchi di dimensione fissa e dalla fusione incrementale dei digest radice; l'output mantiene la coerenza a livello di byte con la specifica di `b3_tree`
- Il target Wasm-GC esegue il percorso a registri scalari, garantendo al contempo portabilità multi-piattaforma e coerenza dell'output
