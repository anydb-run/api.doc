Baseado en Apple M2 Max (ARM64 / ARMv8 NEON) e AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2), compárase o rendemento de `@blake3` fronte ao `blake3` oficial de Rust e [b3_tree](https://github.com/u220/b3_tree) en entrada continua, subárbores por bloques (`hash_blocks`) e consolidación de nodos pai (`merge_root`):

![Comparación do rendemento de MoonBit blake3, Rust blake3 e b3_tree](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Mensaxes curtas (de `hash_64b` a `hash_1k`): compresión directa na ruta de rexistros escalares dun único bloque, evitando latencias de programación e de carga SIMD
- Múltiplos bloques e mensaxes grandes (de `hash_16k` a `hash_4m`): o obxectivo Native distribúe en tempo de execución, segundo as capacidades do procesador, os núcleos de compresión paralela de múltiples bloques para ARMv8 NEON ou x86 AVX2 / AVX-512
- `hash_blocks_4m` e `merge_root`: evalúase o rendemento ao dividir as subárbores de Merkle por tamaño fixo e consolidar incrementalmente os resumos da raíz; a saída mantén a consistencia byte a byte coa especificación de `b3_tree`
- O obxectivo Wasm-GC executa a ruta de rexistros escalares, combinando portabilidade multiplataforma e consistencia da saída
