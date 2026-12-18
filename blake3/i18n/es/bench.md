Basado en Apple M2 Max (ARM64 / ARMv8 NEON) y AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2), se compara el rendimiento de `@blake3` frente a la implementación oficial de Rust `blake3` y [b3_tree](https://github.com/u220/b3_tree) en entradas continuas, subárboles por bloques (`hash_blocks`) y consolidación de nodos padre (`merge_root`):

![Comparación del rendimiento de MoonBit blake3, Rust blake3 y b3_tree](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Mensajes cortos (de `hash_64b` a `hash_1k`): la ruta de registros escalares en un solo bloque comprime directamente, evitando la latencia de planificación y carga de SIMD.
- Múltiples bloques y mensajes grandes (de `hash_16k` a `hash_4m`): el objetivo nativo distribuye en tiempo de ejecución los núcleos de compresión paralela de múltiples bloques, ya sea ARMv8 NEON o x86 AVX2 / AVX-512, según las características del procesador.
- `hash_blocks_4m` y `merge_root`: se evalúa el rendimiento al dividir los subárboles de Merkle en tamaños fijos y consolidar incrementalmente los resúmenes raíz; la salida mantiene consistencia de bytes con la especificación de `b3_tree`.
- El objetivo Wasm-GC ejecuta la ruta de registros escalares, equilibrando la portabilidad multiplataforma y la consistencia de la salida.
