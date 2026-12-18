Basandosi su Apple M2 Max (ARM64) e AMD Ryzen AI Max+ 395 (x86_64), confrontare il throughput di generazione, rendering e verifica di `@captcha` (C nativo/SIMD e Wasm-GC) e di Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) con le dimensioni del canvas predefinite:

![Confronto del throughput tra MoonBit captcha e Rust captcha_verify](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- Per l'intero flusso di generazione, misurare separatamente i tempi di rendering delle particelle e di codifica WebP dinamica; il backend nativo attiva le particelle in array di struct, il disegno dell'illuminazione ambientale con NEON / AVX2 e l'aliasing dei punti luce senza ramificazioni
- La deduzione delle coordinate di suggerimento (`targets`) e la verifica del clic (`verify`) coinvolgono solo il calcolo degli stati di BLAKE3 e WyRand, senza necessità di codificare o decodificare il buffer dei pixel
- Wasm-GC e la versione nativa producono, a parità di configurazione, salt e seed, posizioni di hit identiche per coordinata
